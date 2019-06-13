## Overview

### Main algorithm

There should be two modes. One that finds out why pending liabilities have changed since the previous week and one that finds out why the current pending liabilities exist. These shall be referred to as mode 1 and 2 respectively.

In mode 1:

1. Remove closing balances and zero records since they are irrelevant.
2. Remove records that were later reversed from the ledger. To do so, first sort by serial number and then remove all the records that are followed by matching reversal records. Then, remove the reversal records as well.
3. Get only the transactions from within the last week or plus a day or two. This can be done by sorting by transaction date.
4. For each difference in a pending liability type ('principal', 'interest', 'penalty') from last week
   1. Filter the records by the current pending liability type. E.g. if the current type is penalty, don't include returns or payments but do include late return penalties and late payment penalties.
   2. Attempt to find a record in the ledger that exactly matches the difference. If one isn't found, get all the unbalanced records.
   3. Make sure the sum of the records retrieved in the last step is equal to the difference.
   4. For each record determined to have caused a change
      1. Merge any that are just a single record that was split for no reason
      2. Detect system errors (See [System errors](#System errors)). If the record that caused the system error was not the current one, find the one that was and use it one instead.
      3. Generate strings describing the change based on information from the record (See [Reason strings](#Reason strings))

Mode 2 is pretty much identical to mode 1 except:

- Change records are not limited to the last week
- The previous pending liabilities are always zero

## Ledger parsing

The following is some information about the ledger that is useful to know when parsing it.

### Layout

Each record in the ledger has the following columns.

| srNo   | transactionDate | fromDate   | toDate     | narration | debit | credit | cumulativeBalance |
| ------ | --------------- | ---------- | :--------- | --------- | ----- | ------ | ----------------- |
| number | DD/MM/YYYY      | DD/MM/YYYY | DD/MM/YYYY | string    | 0.00  | 0.00   | 0.00              |

Cumulative balance is only used by closing balance records and contains the cumulative balance of all closing records.

Narration is the most important column as it contains what type of record a row contains. They also contain information that is useful when linking records to other ones. Because there are so many different types and variations of narrations, parsing narrations has its own dedicated page: [Narration parsing](https://github.com/siphomateke/zra-helper/wiki/Ledger-narration-parsing).

### General information

- All values are correct to two decimal places.
- PAYE tax accounts changed at some point to always have two returns in each period.
- WHT tax accounts can have more than one return in each period.
- [Return?] amendments and revisions are always preceded by reversals.
- Reversals can't be reversed.
- Only one reversal per record.
- If a payment was made before it's return was reversed, it will be reversed and converted to an advance payment. However, the advance payment can sometimes appear before the reversal.
- Once reversals are removed, all remaining records of type RETURN (revised, amended, original, provisional) can then be associated with the payments and advance payments that follow.

### Matching payments to returns

Returns:

- won't have payments if the amount is zero.
- can be payed in multiple installments.
- won't necessarily be paid in full at that time.

PAYE and WHT tax accounts sometimes look like this:

| Narration       | Notes                  |
| --------------- | ---------------------- |
| Original return |                        |
| Payment         |                        |
| Payment         |                        |
| Original return |                        |
| Payment         |                        |
| Original return |                        |
| Payment         |                        |
| Original return | PAYE                   |
| Penalty         |                        |
| Original return | Skill development levy |
| Payment         | PAYE                   |
| Payment         | Skill development levy |
| Original return | PAYE                   |
| Original return | Skill development levy |
| Payment         | PAYE                   |
| Payment         | Skill development levy |
| Original return | PAYE                   |
| Original return | Skill development levy |
| Payment         | PAYE                   |
| Payment         | Skill development levy |

The records whose notes say `PAYE` and `Skill development levy` are linked.

### Matching payments to assessments

This is done to output assessment numbers with the payments.

If the payment is against `assessment manual penalty`, it can match the following assessments:

- Being penalty amounting for additional assessment
- Fine for audit assessment

If it's against `assessment liability`, it can match these:

- Additional assessment
- Amended assessment
- Estimated assessment
- Audit assessment

### Narration type notes

#### Payments

- Always less than or equal to what they are paying

#### Late payments

- Can be linked to either assessments or payments and thus can have a PRN or assessment number.

## System errors

Sometimes the ZRA website makes mistakes in the ledger that the tool has to detect.

### Incorrectly rounded up return

This happens when a return is rounded up to the next Kwacha and no longer matches its payment which was not rounded up. Since the pending liability page gets its values from the ledger, it also shows a rounded up amount. Thus, it will appear there are pending liabilities when there are actually none.

To detect this error, check if the difference in the principal pending liability is more than zero but less than a Kwacha. Then, to confirm that the return wasn't just not paid in full, check the corresponding acknowledgement receipt. Its liability amount should be correct and match the payment (or sum of payments).

**Example**:

Since last week there could either be a new return, payment or both.

### Unallocated advance payment

This happens when a payment was made but was incorrectly not allocated to any period or liability and thus converted to an advance payment. This causes a discrepancy between the ledger and pending liabilities as advance payments don't count in pending liabilities.

To detect this error, check if the closing balance for a return's period is zero despite there being advance payments in that period.

**Example**:

Since last week there would be a new return, advance payment and possibly some ordinary payments. The closing balance would be zero but pending liabilities would have the amount of the advance payment.

## Reason strings

Once we have all the records that could have caused a change in pending liabilities from the last week, we can move on to actually generating the output that will be shown to the user.

For each record that caused a change, a string is generated that contains useful information about the record such as its type and when its transaction took place. The details on what the output should be for each record type is given below.

### All records

Almost all strings contain the start period and transaction dates of their corresponding record. The period start date comes first typically in the format `of MM/YY` followed by the transaction date `on DD/MM/YY`.

If there are multiple records that are identical in every way except their amount, they should be merged into a single record. The ZRA website sometimes splits things like assessments into two records for no apparent reason.

Generated reasons that have the same details should be merged to avoid repetition. For example, if there are two late returns and a late payment all with the same PRN, period and transaction date, they should be written as follows:

```
Late return,
Late payment,
Late payment
(PRN:100123456789)
of MM/YY
on DD/MM/YY
```

### Original return

```
MM/YY Return
on DD/MM/YY
```

### Original return under income tax account

Since this return is a provisional return and has a period that spans the whole year, there isn't much point including the month the period started.

```
YYYY Return
on DD/MM/YY
```

### Amended return

```
MM/YY Amended return
on DD/MM/YY
```

### Provisional return

```
YYYYQ2 Return
on DD/MM/YY
```

### Revised provisional return

```
YYYYQ2 Revised provisional return
on DD/MM/YY
```

### Payment

```
Payment
(PRN:100123456789)
of MM/YY
on DD/MM/YY
```

If the payment has a quarter, it should be included:

```
Payment
(PRN:100123456789)
of YYYYQ2
on DD/MM/YY
```

If the payment is against 'assessment penalty' or 'assessment manual liability'

```
Payment
(PRN:100123456789)
of MM/YY
Assessment
(<assessment number>)
on DD/MM/YY
```

The assessment number can be retrieved from an assessment in the same period.

### Late payment (interest or penalty)

```
Late payment
(PRN:100123456789)
of MM/YY
on DD/MM/YY
```

If the late payment had an assessment number or if there was an assessment in the same period:

```
Late payment
(PRN:100123456789)
of MM/YY
Assessment
(<assessment number>)
on DD/MM/YY
```

### Late return penalty

```
Late return
of MM/YY
on DD/MM/YY
```

### Assessments

```
Assessment
(<assessment number>)
of MM/YY
on DD/MM/YY
```

### Amended assessment

```
Amended
Assessment
(<assessment number>)
of MM/YY
on DD/MM/YY
```

### Penalty for amended assessment

```
Assessment refund
(<assessment number>)
of MM/YY
on DD/MM/YY
```

### Refund offset

```
Refund offset
of MM/YY
on DD/MM/YY
```

### Refund paid

```
Refund paid
of MM/YY
on DD/MM/YY
```

### Being posting opening balance migrated

```
MM/YY
on DD/MM/YY
```

### Being reversal of a duplicated payment

```
MM/YY
on DD/MM/YY
```

### Being reversal of replicated transaction

```
MM/YY
on DD/MM/YY
```

### Being penalty imposed for under estimation for provisional tax

```
Under estimation
of 2017 prov tax
on 13/05/17
```

### Special cases

#### Original return that was incorrectly rounded up

```
System error
MM/YY Return
does not match
ledger,
ledger incorrect
```

> See the [Incorrectly rounded up return](#Incorrectly rounded up return) system error for more information.

#### Unallocated advance Payment

```
System error
Payment
(PRN:100123456789)
of MM/YY
on DD/MM/YY
not reflected
reflected in ledger
```

The `not reflected` line refers to it not being reflected in pending liabilities.

> See the [Unallocated advance payment](#Unallocated advance payment) system error for more information.

#### Partially paid return filed in the last week

```
Payment
(PRN:1000)
of MM/YY
on DD/MM/YY
less by amount
```

## Safety checks

Since the ZRA website is prone to error, we need some kind of assurance that the output of the tool is correct. To do this, we should prefer explicitly checking things rather than assuming they will be a certain way.

The following are some things that should be done to determine if the output of the tool is correct.

- Check if payments don't add up to what they are paying but almost do. This usually means the return was rounded up but in case that couldn't be confirmed, the user should still be made aware that something might be wrong.
- Validate parsed narrations:
  - Make sure the narration has a type
  - Make sure the expected meta data for that type is present
- Make sure closing balances exist for each period.
- Check if PRN, assessment number or any other details are null or undefined when they shouldn't be.
- Check if narrations use the amount column (debit or credit) expected for their type. For example, payments' amounts should be in credit and returns' amounts should be in debit.
- One return per period except if WHT or PAYE
