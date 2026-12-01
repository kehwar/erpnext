# ERP-003: Customer sales-allocation balancing

- Category: product
- Status: active
- Reviewed against: [v15.127.0 integration review](README.md#v151270-integration-review)

## Purpose

Save customers with automatic balancing of sales-team percentages rather than requiring users to correct their total manually. Core Customer validation owns the rejection; the exact reason a supported app-level override was unsuitable is not recorded in the originating commit.

## Behavior and implementation

[Customer controller](../../erpnext/selling/doctype/customer/customer.py), `Customer.validate()`:

- Official base: a nonempty sales team whose percentages do not sum exactly to 100 raises a validation error.
- Original fork: deviations within `0.00001` were accepted. Otherwise, the last allocation was set to the remainder rounded to two decimal places.
- After the v15.127.0 merge: compare the sum at the configured precision of `allocated_percentage`, as upstream does. If it differs from 100 at that precision, put the rounded remainder in the last row instead of rejecting the Customer. Earlier rows are unchanged.

A single member is brought to 100 at field precision. An empty team is unchanged. The last allocation can still be negative if the preceding rows exceed 100. The calculation does not add post-adjustment validation or normalize earlier rows with finer precision.

Originating commit: `b292abe75b`.

## Verification

No regression assertions were added for automatic balancing. Existing [Customer tests](../../erpnext/selling/doctype/customer/test_customer.py) provide broader regression checks:

```bash
bench --site <test-site> run-tests --app erpnext --module erpnext.selling.doctype.customer.test_customer
```

Add cases for an exact total, near-tolerance totals, under/over-allocation, one/zero rows, finer precision, and preceding percentages above 100. Verify persisted values and intended handling of negative results.

An isolated check of `Customer.validate()` covered empty and single-row teams, under-allocation, floating-point drift, three-decimal precision, and a negative remainder. Bench tests and checks of saved values remain pending.

## Upstream maintenance

Official v15.127.0 uses precision-aware `flt` but rejects totals outside tolerance. It does not replace the fork's auto-balancing.

During merges, preserve or explicitly revise the auto-balancing policy and review interactions with field precision and other sales-team validators. Retire if official behavior provides the desired policy or the fork intentionally returns to strict validation.
