# _Sometimes the test doesn't even want to run itself_

Let's earn our bonuses and do some high-end financial software implementation:

```java
interface PiggyBankAccounts {
    class AccountAlreadyExists extends RuntimeException {
        private UUID accountId;

        public AccountAlreadyExists(UUID accountId) {

            this.accountId = accountId;
        }

        @Override
        public String toString() {
            return String.format("Account already exists for %s.",
                                 accountId);
        }
    }

    class AccountDoesNotExist extends RuntimeException {
        private UUID accountId;

        public AccountDoesNotExist(UUID accountId) {

            this.accountId = accountId;
        }

        @Override
        public String toString() {
            return String.format("Account does not exist for %s.",
                                 accountId);
        }
    }

    class InsufficientFunds extends RuntimeException {
        private UUID accountId;
        private int requestedAmount;
        private int currentBalance;

        public InsufficientFunds(UUID accountId, int requestedAmount,
                                 int currentBalance) {
            this.accountId = accountId;
            this.requestedAmount = requestedAmount;
            this.currentBalance = currentBalance;
        }

        @Override
        public String toString() {
            return String.format(
                    "Insufficient funds in account %s for requested" +
                    " amount: %s. Current balance is: %s.",
                    accountId,
                    requestedAmount,
                    currentBalance);
        }
    }

    /**
     * Opens an account.
     * @throws {@link PiggyBankAccounts.AccountAlreadyExists} if there is
     * an existing account using {@code accountId}.
     * @apiNote {@code cash} must be positive.
     */
    void open(UUID accountId, int cash) throws AccountAlreadyExists;

    /**
     * Deposit cash in an account.
     * @throws {@link PiggyBankAccounts.AccountDoesNotExist} if there is
     * no existing account using {@code accountId}.
     * @apiNote {@code cash} must be positive.
     */
    void deposit(UUID accountId, int cash) throws AccountDoesNotExist;

    /**
     * Attempt to withdraw cash from an account.
     * @throws InsufficientFunds if the current balance does not cover
     * {@code requestedAmount}.
     * @throws {@link PiggyBankAccounts.AccountDoesNotExist} if there is
     * no existing account using {@code accountId}.
     * @apiNote {@code requestedAmount} must be positive.
     */
    void withdraw(UUID accountId, int requestedAmount)
            throws AccountDoesNotExist, InsufficientFunds;

    /**
     * Closes the account, forgetting {@code accountId}
     * @param accountId
     * @throws {@link PiggyBankAccounts.AccountDoesNotExist} if there is
     * no existing account using {@code accountId}.
     * @return The final balance.
     */
    int close(UUID accountId) throws AccountDoesNotExist;
}

public class Bank {
    private final Map<UUID, Integer> accountBalances = new HashMap<>();

    /**
     * Execute a transaction, supplying a {@link PiggyBankAccounts} that
     * is valid for the duration of the transaction.
     * @apiNote Commits the effects made on the {@link PiggyBankAccounts}
     * on successful completion of {@code action}. Any exception thrown
     * by {@code action} rolls the effects back.
     * @implNote Accounts may earn interest and log a transaction
     * history, so the implementation should have some notion of time to
     * mark the effects of a transaction. This is presumably UTC.
     * @param action
     */
    public void transaction(Consumer<PiggyBankAccounts> action) {
        final PiggyBankAccounts piggyBankAccounts =
                new PiggyBankAccounts() {
                    @Override
                    public void open(UUID accountId, int cash)
                            throws AccountAlreadyExists {
                        if (null !=
                            accountBalances.putIfAbsent(accountId, cash)) {
                            throw new AccountAlreadyExists(accountId);
                        }
                    }

                    @Override
                    public void deposit(UUID accountId, int cash)
                            throws AccountDoesNotExist {
                        if (null == accountBalances.computeIfPresent(
                                accountId,
                                (unused, balance) -> cash + balance)) {
                            throw new AccountDoesNotExist(accountId);
                        }
                    }

                    @Override
                    public void withdraw(UUID accountId,
                                         int requestedAmount)
                            throws InsufficientFunds, AccountDoesNotExist {
                        if (null == accountBalances.computeIfPresent(
                                accountId,
                                (unused, balance) -> {
                                    if (requestedAmount <= balance) {
                                        return balance - requestedAmount;
                                    } else throw new InsufficientFunds(
                                            accountId,
                                            requestedAmount,
                                            balance);
                                })) {
                            throw new AccountDoesNotExist(accountId);
                        }
                    }

                    @Override
                    public int close(UUID accountId)
                            throws AccountDoesNotExist {
                        return Optional
                                .of(accountBalances.get(accountId))
                                .orElseThrow(() -> new AccountDoesNotExist(
                                        accountId));
                    }
                };

        action.accept(piggyBankAccounts);
    }
}
```

What have we got here? A model of simple cash accounts - so no inter-account transfers, external payments, nostros and vostros. Lots of piggy banks, with UUIDs to distinguish them.

There is a transactional API that executes actions on the accounts; the interface of `PiggyBankAccounts` is a passive one - it records the effect of an operation, but doesn't engage with other systems to realise the effect in the real world.

So when an ATM dispenses money, that is because some code in an action first called `.withdraw` and then instructed the ATM to dispense the cash as a following step in that action. If `.withdraw` fails, there is no effect and no cash is dispensed; if the cash can't be dispensed in the real world, the effect of the transaction on the account is rolled back. Note that our implementation here doesn't actually implement rollback yet, but we have to start somewhere.

What's a good property to test at this point? If a piggy bank account doesn't allow an overdraft and there are no transaction charges, then we would expect the customer to be able to close the account at any time regardless of what happened before. 

We are trying to come up with a property that is not simply a replication of the internal logic of the system under test, so we don't have the test plan keep track of deposits and withdrawals, as that would be simply replicating logic we're testing in the test itself. In fact, we won't in general actually know exactly how much money should be in the account because of interest, although that isn't baked into the implementation yet.

A test case for this is a plan consisting of steps - the plan will execute the steps to drive the bank and then apply expectations checking. This is a common pattern for testing stateful systems, and is accommodated nicely by Americium. Let's start with a test for just one account - we have a lump sum of cash that is distributed in separate deposits; we also attempt to withdraw sums of cash up to the lump sum in value. So all in all, we should have either no money at all when we close the account, or perhaps a positive amount due to interest.

This is a big one:

```java
class TestPlan {
    TestPlan(UUID accountId, int availableToDeposit,
             int targetToWithdraw, Step step) {
        this.accountId = accountId;
        this.availableToDeposit = availableToDeposit;
        this.targetToWithdraw = targetToWithdraw;
        this.step = step;
    }

    static class Step {
        final Consumer<PiggyBankAccounts> action;
        final Optional<Step> followingStep;

        Step(Consumer<PiggyBankAccounts> action,
             Optional<TestPlan.Step> followingStep) {
            this.action = action;
            this.followingStep = followingStep;
        }

        void executeUsing(Bank bank) {
            bank.transaction(action);

            // This is costly in terms of stack space, but is only test
            // code, so....
            followingStep.ifPresent(value -> value.executeUsing(bank));
        }
    }

    private Step followingStep(Consumer<PiggyBankAccounts> action) {
        return new Step(action, Optional.of(step));
    }

    private final UUID accountId;

    private final int availableToDeposit;

    private final int targetToWithdraw;

    private final Step step;

    public static TestPlan closure(UUID accountId,
                                   int lumpSum,
                                   int expectedFinalBalance) {
        Preconditions.checkArgument(expectedFinalBalance <= lumpSum);

        return new TestPlan(accountId,
                            lumpSum,
                            lumpSum - expectedFinalBalance,
                            new Step(piggyBankAccounts -> {
                                final int closingBalance =
                                        piggyBankAccounts.close(accountId);
                                assertThat(closingBalance,
                                           greaterThanOrEqualTo(
                                                   expectedFinalBalance));
                                System.out.format(
                                        "Closed and validated," +
                                        " expected final balance is %d," +
                                        " closing balance is: %d.\n",
                                        expectedFinalBalance,
                                        closingBalance);
                            }, Optional.empty()));
    }

    public TestPlan deposition(int cash) {
        Preconditions.checkArgument(1 <= availableToDeposit);

        return new TestPlan(accountId,
                            availableToDeposit - cash,
                            targetToWithdraw,
                            followingStep(piggyBankAccounts -> {
                                piggyBankAccounts.deposit(accountId, cash);
                                System.out.println("Deposited.");
                            }));
    }

    public TestPlan withdrawal(int requestedAmount) {
        Preconditions.checkArgument(1 <= targetToWithdraw);

        return new TestPlan(accountId,
                            availableToDeposit,
                            targetToWithdraw - requestedAmount,
                            followingStep(piggyBankAccounts -> {
                                piggyBankAccounts.withdraw(accountId,
                                                           requestedAmount);
                                System.out.println("Withdrawn.");
                            }));
    }

    public TestPlan opening() {
        return new TestPlan(accountId,
                            0,
                            0,
                            followingStep(piggyBankAccounts -> {
                                piggyBankAccounts.open(accountId,
                                                       availableToDeposit -
                                                       targetToWithdraw);
                                System.out.println("Opened.");
                            }));
    }

    public Trials<TestPlan> extend() {
        if (0 == availableToDeposit && 0 == targetToWithdraw)
            return api().only(this);

        final List<Map.Entry<Integer, Trials<TestPlan>>> choices =
                new LinkedList();

        if (1 <= availableToDeposit) {
            choices.add(Map.entry(2,
                                  api().integers(1, availableToDeposit)
                                       .map(this::deposition)));
        }

        if (1 <= targetToWithdraw) {
            choices.add(Map.entry(2,
                                  api().integers(1, targetToWithdraw)
                                       .map(this::withdrawal)));
        }

        choices.add(Map.entry(1, api().only(opening())));

        return api()
                .alternateWithWeights(choices)
                .flatMap(plan -> plan.extend());
    }

    public void executeUsing(Bank bank) {
        step.executeUsing(bank);
    }
}


final Trials<TestPlan> testPlans = api()
        .integers(1, 1000)
        .flatMap(lumpSum -> api()
                .integers(1, lumpSum)
                .flatMap(expectedFinalBalance -> TestPlan
                        .closure(UUID.randomUUID(),
                                 lumpSum,
                                 expectedFinalBalance)
                        .extend()));

try {
    testPlans.withLimit(10).supplyTo(testPlan -> {
        try {
            testPlan.executeUsing(new Bank());
        } catch (Throwable t) {
            System.out.println(t);
            throw t;
        }
    });
} catch (TrialsFactoring.TrialException exception) {
    System.out.println(exception);
}
```

What do we see?

```
Opened.
Insufficient funds in account 23413da8-8f5e-4155-873e-7f68dba2434f for requested amount: 1. Current balance is: -11.
Opened.
Closed and validated, expected final balance is 105, closing balance is: 105.
Opened.
Deposited.
Deposited.
Deposited.
Deposited.
Insufficient funds in account 95102872-f725-4ea6-a6e8-3b9402ca7698 for requested amount: 746. Current balance is: 533.
Opened.
Withdrawn.
Withdrawn.
Closed and validated, expected final balance is 40, closing balance is: 40.
Opened.
Deposited.
Withdrawn.
Withdrawn.
Closed and validated, expected final balance is 43, closing balance is: 43.
Opened.
Deposited.
Insufficient funds in account 7b1c65e1-84f6-4b41-9258-6285da5defbb for requested amount: 374. Current balance is: -166.
```

This is awkward - it seems that most of the time, the trials are passing, but every now and then we have a badly constructed test plan that tries to overdraw from the account, so the _test itself is causing a fault_.

In our haste to avoid duplicating the logic of the system under test, we have allowed test plans to split the deposits and withdrawals and arbitrary ways - although they both total to the lump sum, there is no coordination between the two, so a test plan's step can try to overdraw.
