## Narration type descriptions

### Advance payment

An advance payment is an amount credited to you but not allocated to any period unless (until) it's reallocated.

Basically advance payments don't have a matching return at the current time. If you enter a payment with period and return details and it goes in the system and for whatever reason doesn't link up, then it's an advance payment at that time. Advance payments belong to that period but don't necessary match a return.

Commonly an advance payment would be the overflow amount if the payment is more than the return amount.

### Provisional returns

A provisional return is like an advance return for income tax. You make a guess at your profit for the coming year and tax based on it. Then you make quarterly payments as if you owe that money but you can adjust the amount at any time for the remaining quarters. You can also pay more in advance, even all four quarters at once. Then at year end you have the actual profit and tax and you count what you payed and pay the balance or get a refund. Except you can't pay less than two thirds of the guess by the end of the year or you get a penalty.

**Example**:

> TODO: Fix these examples

| Narration                         | Debit | Credit |
| --------------------------------- | ----- | ------ |
| provisional return Q1             | 150   |        |
| payment                           |       | 150    |
| payment                           |       | 150    |
| provisional return Q2             | 150   |        |
| provisional return Q3             | 150   |        |
| payment                           |       | 150    |
| provisional return Q4             | 150   |        |
| payment                           |       | 150    |
| reversal of provisional return Q1 |       | 150    |
| reversal of provisional return Q2 |       | 150    |
| reversal of provisional return Q3 |       | 150    |
| reversal of provisional return Q4 |       | 150    |
| reversal of payment               | 150   |        |
| reversal of payment               | 150   |        |
| reversal of payment               | 150   |        |
| reversal of payment               | 150   |        |
| original return                   | 800   |        |
| payment                           |       | 150    |
| payment                           |       | 150    |
| payment                           |       | 150    |
| payment                           |       | 150    |
| payment                           |       | 200    |

| Narration                     | Debit | Credit |
| ----------------------------- | ----- | ------ |
| provQ1                        | 150   |        |
| payment                       |       | 150    |
| payment                       |       | 150    |
| revised provQ2                | 800   |        |
| payment                       |       | 2900   |
| revised provQ3                | 800   |        |
| revised provQ4                | 800   |        |
| reversal of provQ1            |       | 150    |
| reversal of revised provQ2    |       | 800    |
| reversal of revised provQ3    |       | 800    |
| reversal of revised provQ4    |       | 800    |
| reversal of payment           | 150   |        |
| reversal of payment           | 150   |        |
| reversal of payment           | 2900  |        |
| original return               | 900   |        |
| payment                       |       | 150    |
| payment                       |       | 150    |
| payment                       |       | 2900   |

### Amended return

An amended return is when you filed a return wrong and had to file it again.

**Example**:

| Narration                     | Debit | Credit |
| ----------------------------- | ----- | ------ |
| Original Return               | 500   |        |
| Reversal of - original return |       | 500    |
| Amended Return                | 450   |        |
| Reversal of - amended return  |       | 450    |
| Amended Return                | 300   |        |
| Payment                       |       |        |

## All possible narrations

The following table lists some of the various possible narrations that can be found in the ledger along with whether they affect debit or credit. Many of them can be mixed and matched with other ones to create new variations. All of them also have reversed variations that may be indicated by a "REVERSAL OF - " at the beginning of the narration or a "-Reversed" at the end.

| Description                                                  | Debit | Credit |
| ------------------------------------------------------------ | ----- | ------ |
| TARPS Balance as of 31/10/2013                               | 1.00  | 0.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2013) from (Legacy Payment receipt no: 1234567) | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) for Quarter {Q1} | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) for Quarter {Q2} | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) for Quarter {Q3} | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) for Quarter {Q4} | 0.00  | 1.00   |
| Advance payment from  HENSON  Ref. PRN: 100000000000 (Payment Date: 01-JAN-2018) via. Reallocation | 0.00  | 1.00   |
| Closing Balance - 01/01/2018 to 31/12/2018                   | 0.00  |        |
| Closing Balance - 01/01/2018 to 31/12/2018                   |       | 1.00   |
| Late Payment Interest                                        | 1.00  | 0.00   |
| Late Payment Interest(10000000000123)                        | 1.00  | 0.00   |
| Late Payment Penalty                                         | 1.00  | 0.00   |
| Late Payment Penalty(10000000000123)                         | 1.00  | 0.00   |
| Late Return Penalty                                          | 1.00  | 0.00   |
| Late Payment Interest-Reversed                               | 0.00  | 1.00   |
| Late Payment Penalty-Reversed                                | 0.00  | 1.00   |
| Late Return Penalty-Reversed                                 | 0.00  | 1.00   |
| Provisional Return (01/01/2018-31/03/2018)                   | 1.00  | 0.00   |
| Provisional Return (01/04/2018-30/06/2018)                   | 1.00  | 0.00   |
| Provisional Return (01/07/2018-30/09/2018)                   | 1.00  | 0.00   |
| Provisional Return (01/10/2018-31/12/2018)                   | 1.00  | 0.00   |
| Revised Provisional Return (01/01/2018-31/03/2018)           | 1.00  | 0.00   |
| Original Return                                              | 1.00  | 0.00   |
| Amended Return                                               | 1.00  | 0.00   |
| Audit assessment from Audit Module (Assessment No : 10000000000000) (14 digits) | 1.00  | 0.00   |
| Additional assessment from Assessment Module (Assessment No : 10000000000000) | 1.00  | 0.00   |
| Additional assessment from Assessment Module (Assessment No : 10000000000000)(10000000000000) | 1.00  | 0.00   |
| Fine for Audit assessment                                    | 1.00  | 0.00   |
| Being penalty amounting to 0.00 imposed under section 100(1)(e)(i)(A) for Additional assessment for the Return Period 01/01/2018 to 31/01/2018 | 1.00  | 0.00   |
| Amended assessment from Objection And Appeals Module (Assessment No : 10000000000000) | 0.00  | 1.00   |
| Penalty for Amended assessment                               | 0.00  | 1.00   |
| Refund Offset (PRN: 100000000000 ,Refund Period : 01-JAN-2018 to 31-JAN-2018 ) | 0.00  | 1.00   |
| Refund Paid                                                  | 1.00  | 0.00   |
| Refund Paid.                                                 | 1.00  | 0.00   |
| Being posting of opening balance migrated from multiple account number-10000000/100. | 0.00  | 1.00   |
| Being reversal of a duplicated payment for the period December 2013 receipt number 1234567. | 1.00  | 0.00   |
| Being reversal of a transaction processed on Tax online, replicated on TARPS for the period December 2013. | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) for Quarter {Q1} | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) for Quarter {Q2} | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) for Quarter {Q3} | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) for Quarter {Q4} | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2013) from (Legacy Payment receipt no: 1234567) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) via. Reallocation | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against INTEREST (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against INTEREST (Payment Date: 01-JAN-2013) from (Legacy Payment receipt no: 1234567) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against LATE RETURN PENALTY (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against LATE RETURN PENALTY (Payment Date: 01-JAN-2013) from (Legacy Payment receipt no: 1234567) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PAYMENT PENALTY (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against PAYMENT PENALTY (Payment Date: 01-JAN-2013) from (Legacy Payment receipt no: 1234567) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against ASSESSMENT LIABILITY (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| Payment Reconciliation (PRN: 100000000000 ) against ASSESSMENT MANUAL PENALTY (Payment Date: 01-JAN-2018) | 0.00  | 1.00   |
| REVERSAL OF - Payment Reconciliation (PRN: 100000000000 ) against PRINCIPAL LIABILITY (Payment Date: 01-JAN-2018) | 1.00  | 0.00   |
| Being Penalty amounting 1000.00 imposed for under estimation for Provisional tax for the Return Period 01-JAN-18 - 31-DEC-18 | 1.00  | 0.00   |