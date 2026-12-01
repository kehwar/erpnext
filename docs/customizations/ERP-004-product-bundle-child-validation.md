# ERP-004: Product Bundle child-validation correction

- Category: product
- Status: active
- Reviewed against: [v15.127.0 integration review](README.md#v151270-integration-review)

## Purpose

Detect active nested Product Bundles using the bundle's item relationship rather than assuming its document name matches the item code. This adjusts an internal validation lookup. The motivating dataset and why an app-level override was unsuitable are not documented.

## Behavior and implementation

[Product Bundle controller](../../erpnext/selling/doctype/product_bundle/product_bundle.py), `ProductBundle.validate_child_items()`, changes the existence filter:

```python
# Official base
{"name": item.item_code, "disabled": 0}
# Custom
{"new_item_code": item.item_code, "disabled": 0}
```

The existing error still rejects a child that is an active bundle. Disabled bundles remain excluded. The v15.127.0 merge also keeps the upstream self-reference, reverse-nesting, UOM, and quantity checks. `autoname()` normally assigns `name = new_item_code`, so both lookups are equivalent for normally named records. The distinguishing case requires a record where the document name and item code differ; its practical occurrence has not been established.

Originating commit: `de29fc6fad`.

## Verification

The upstream [Product Bundle tests](../../erpnext/selling/doctype/product_bundle/test_product_bundle.py) now cover self-reference, reverse nesting, and UOM conversion. They do not cover differing bundle names and item codes. Run the upstream suite on a disposable site:

```bash
bench --site <test-site> run-tests --app erpnext --module erpnext.selling.doctype.product_bundle.test_product_bundle
```

Add a persistent regression test for the item-code lookup, including active and disabled child bundles. Establish a realistic reproducer before claiming a production bug is fixed.

Initial review: source/history inspected; runtime tests not run.

## Upstream maintenance

Official v15.127.0 still queries by `name`. An isolated check confirmed that the merged method rejects self-reference and an active bundle whose name differs from its item code. The check also accepted a disabled bundle and an ordinary item. Database and broader bundle checks remain pending.

Retire if upstream uses the item relationship or guarantees equivalence for all supported records and the original reproducer no longer needs the change.
