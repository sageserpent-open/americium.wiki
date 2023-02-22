# _Sometimes the test doesn't even want to run itself_

Let's earn our bonuses and do some high-end financial software implementation:

```java
interface PiggyBankAccounts {
    class AccountAlreadyExists extends Exception {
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

    class InsufficientFunds extends Exception {
        private UUID accountId;
        private BigDecimal requestedAmount;
        private BigDecimal currentBalance;

        public InsufficientFunds(UUID accountId, BigDecimal requestedAmount,
                                 BigDecimal currentBalance) {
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
     */
    void open(UUID accountId, BigDecimal cash) throws AccountAlreadyExists;

    /**
     * Deposit cash in an account.
     * @apiNote The amount must be positive.
     */
    void deposit(UUID accountId, BigDecimal cash);

    /**
     * Attempt to withdraw cash from an account.
     * @throws InsufficientFunds if the current balance does not cover
     * {@code requestedAmount}.
     */
    void withdraw(UUID accountId, BigDecimal requestedAmount)
            throws InsufficientFunds;

    /**
     * Closes the account, forgetting {@code accountId}
     * @param accountId
     * @return The final balance.
     */
    BigDecimal close(UUID accountId);
}

public class JustPinMoneyChange {
    /**
     * Execute a transaction, supplying a {@link PiggyBankAccounts} that
     * is valid for the duration of the transaction.
     * @apiNote Commits the effects made on the {@link PiggyBankAccounts}
     * on successful completion of {@code action}. Any exception thrown
     * by {@code action} rolls the effects back.
     * @implNote Accounts may earn interest and log a transaction 
     * history, so we use {@code when} to place the transaction effects 
     * in time.
     * @param action
     * @param when
     */
    public void transaction(Consumer<PiggyBankAccounts> action,
                            Instant when) {
    }
}
```

What have we got here? A model of simple cash accounts - so no inter-account transfers, external payments, nostros and vostros. Lots of piggy banks, with UUIDs to distinguish them.

There is a transactional API that executes actions on the accounts; the interface of `PiggyBankAccounts` is a passive one - it records the effect of an operation, but doesn't engage with other systems to realise the effect in the real world.

So when an ATM dispenses money, that is because some code in an action first called `.withdraw` and then instructed the ATM to dispense the cash as a following step in that action. If `.withdraw` fails, there is no effect and no cash is dispensed; if the cash can't be dispensed in the real world, the effect of the transaction on the account is rolled back.

What's a good property to test here? If a piggy bank account doesn't allow an overdraft and there are no transaction charges, then we would expect the customer to be able to close the account at any time regardless of what happened before. 

We are trying to come up with a property that is not simply a replication of the internal logic of the system under test, so we don't have the test plan keep track of deposits and withdrawals, as that would be simply replicating logic we're testing in the test itself. In fact, we don't actually know exactly how much money should be in the account because of interest.

The test case for this is series of steps - the test will execute the steps and then apply expectations checking. This is a common pattern for testing stateful systems, but can be accommodated nicely by Americium. Let's start with a test for just one account - we have a lump sum of cash that is distributed in separate deposits; we also attempt to withdraw sums of cash up to the lump sum in value. So all in all, we should have either no money at all when we close the account, or perhaps a positive amount due to interest.






TODO: try splitting a budget into deposits and a lesser amount into withdrawals - the closing balance should be >= the difference.


