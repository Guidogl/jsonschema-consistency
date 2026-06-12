# jsonschema (Python) patterns — deep reference

Target: jsonschema 4.18+ with the `referencing` library. Read this when a SKILL.md rule
needs justification or `$ref`/error handling gets intricate.

## 1. Migration map: legacy → modern

| Legacy (do not write) | Modern replacement | Changed |
| --- | --- | --- |
| `jsonschema.validate(i, s)` as the workhorse | draft-pinned validator instance + `iter_errors` | practice |
| `RefResolver(base_uri, schema)` / `resolver=` | `referencing.Registry` + `registry=` | deprecated 4.18 |
| `jsonschema.FormatChecker()` ad hoc | `Draft202012Validator.FORMAT_CHECKER` (or a configured `FormatChecker`) | convenience |
| draft-implicit validation | `validator_for(schema)` / explicit `DraftXXXValidator` | correctness |
| `ErrorTree` spelunking for UX | `best_match` + `.context` recursion | practice |
| validating with `cls=` kwarg of `validate()` per call | construct the validator once | perf |

## 2. Validator selection

```python
from jsonschema.validators import validator_for
from jsonschema import Draft202012Validator, Draft7Validator

# Honor the schema's own declaration (best for schemas you receive):
cls = validator_for(schema)          # falls back to latest if $schema absent
cls.check_schema(schema)
v = cls(schema)

# Pin explicitly (best for schemas you own):
v = Draft202012Validator(schema, format_checker=Draft202012Validator.FORMAT_CHECKER)
```

Draft semantic deltas that bite when mismatched:

| Concern | draft-07 | 2020-12 |
| --- | --- | --- |
| tuples | `items: [s1, s2]` | `prefixItems: [s1, s2]` (+ `items` = rest) |
| extra evaluation | — | `unevaluatedProperties` / `unevaluatedItems` |
| `$defs` | `definitions` (convention) | `$defs` (specified) |
| dynamic refs | — | `$dynamicRef`/`$dynamicAnchor` |
| exclusiveMinimum | boolean modifier (draft-04 only) | number (04→06 change) |

Unknown keywords are silently ignored in every draft — a 2020-12 schema run under
Draft7Validator simply doesn't enforce `prefixItems`. That's why `$schema` declaration +
matched validator is non-negotiable.

## 3. Format checking, fully

```python
from jsonschema import Draft202012Validator, FormatChecker

v = Draft202012Validator(schema, format_checker=Draft202012Validator.FORMAT_CHECKER)

# custom format
checker = FormatChecker()
@checker.checks("sku", raises=ValueError)
def is_sku(value):
    return bool(re.fullmatch(r"[A-Z]{2}-\d{6}", value))
v = Draft202012Validator(schema, format_checker=checker)
```

- Dependency layers: bare install checks only formats with stdlib support
  (`ipv4`, `regex`, `date` ...); `pip install "jsonschema[format-nongpl]"` (or
  `[format]`) brings `email`, `uri`, `hostname`, strict `date-time`, `idn-*` checkers.
  An uninstalled checker means that format **passes** — no warning.
- Format checks apply to strings only (non-strings pass `format` by spec).
- CI guard: assert `"email" in checker.checkers` (or test a known-bad instance) so an
  environment missing extras fails loudly.

## 4. $ref with referencing.Registry

```python
import json
from pathlib import Path
from referencing import Registry, Resource
from jsonschema import Draft202012Validator

# Load every schema in a directory, keyed by its $id
resources = []
for p in Path("schemas").glob("*.json"):
    schema = json.loads(p.read_text())
    resources.append((schema["$id"], Resource.from_contents(schema)))

registry = Registry().with_resources(resources)

order_schema = json.loads(Path("schemas/order.json").read_text())
v = Draft202012Validator(order_schema, registry=registry)
```

- `Resource.from_contents` infers the dialect from the resource's `$schema`; supply
  `default_specification=` for bare fragments.
- Refs resolve by URI against `$id` — exactly like Ajv; nothing touches the network or
  filesystem at validation time. Unregistered ref → `Unresolvable` at first use.
- Dynamic retrieval (when you *want* lazy file loading) is supported by passing a
  `retrieve=` callable to `Registry` — keep it deterministic (local files only).
- In-schema-bundle refs (`"$ref": "#/$defs/address"`) need no registry at all.

## 5. Error objects and reporting

```python
errors = sorted(v.iter_errors(instance), key=lambda e: e.json_path)
for e in errors:
    print(e.json_path, e.validator, e.message)
    # e.absolute_path: deque(['items', 0, 'price'])
    # e.validator_value: the schema value of the failing keyword
    # e.schema_path: path within the schema
    # e.instance: the offending value

from jsonschema.exceptions import best_match
headline = best_match(v.iter_errors(instance))   # None when valid
```

- **Combinator recursion**: `anyOf`/`oneOf` errors carry sub-errors in `e.context` —
  a useful reporter recurses:

  ```python
  def leaves(err):
      if not err.context:
          yield err
      for sub in err.context:
          yield from leaves(sub)
  ```

  `best_match` already implements a sensible "deepest, most relevant" heuristic.
- `e.json_path` (`$.items[0].price`) is display-friendly; `e.absolute_path` is the
  programmatic deque (empty at root).
- `v.is_valid(instance)` for boolean-only hot paths (stops early).
- `ErrorTree(v.iter_errors(i))["items"][0].errors` for keyword-indexed access when
  building per-field form errors.

## 6. Applying defaults (the supported extension)

Validation never mutates. To fill `default:` values, extend the validator (the
documented pattern, condensed):

```python
from jsonschema import Draft202012Validator, validators

def extend_with_default(validator_class):
    validate_properties = validator_class.VALIDATORS["properties"]

    def set_defaults(validator, properties, instance, schema):
        for prop, subschema in properties.items():
            if isinstance(subschema, dict) and "default" in subschema:
                instance.setdefault(prop, subschema["default"])
        yield from validate_properties(validator, properties, instance, schema)

    return validators.extend(validator_class, {"properties": set_defaults})

DefaultFillingValidator = extend_with_default(Draft202012Validator)
DefaultFillingValidator(schema).validate(config)   # config now has defaults
```

Caveats: it mutates the instance (by design here), fills only object properties, and
interacts oddly with `anyOf` branches — use it for *config loading*, not API
validation. The same `validators.extend` mechanism adds custom keywords.

## 7. Schema testing template

```python
import pytest

def test_schema_is_valid():
    Draft202012Validator.check_schema(SCHEMA)

@pytest.mark.parametrize("instance", VALID_EXAMPLES)
def test_accepts(instance):
    assert validator.is_valid(instance)

@pytest.mark.parametrize("instance,fragment", [
    ({}, "required"),
    ({"email": "nope", **BASE}, "format"),
])
def test_rejects(instance, fragment):
    errs = list(validator.iter_errors(instance))
    assert errs and any(fragment in e.schema_path for e in errs)
```

The reject cases are the ones that catch missing format checkers, draft mismatches, and
schema typos — never ship a schema with only happy-path tests.

## 8. Performance notes

- Validator construction is the expensive step; per-call `validate()` re-does it.
  Module-level validators, or an `lru_cache` keyed by schema id.
- `is_valid` short-circuits; `iter_errors` walks everything — choose per call site.
- For very hot loops on huge payloads, consider `fastjsonschema` (compiles to Python)
  — but only after measuring; correctness/ecosystem favors `jsonschema`.

## 9. Review checklist

1. `validate()` calls in loops; validators rebuilt per request.
2. `format:` reliance with no `format_checker` (or missing `[format]` extras).
3. `$schema` absent from schema files; draft mismatch between schema and validator.
4. `RefResolver`/`resolver=` anywhere.
5. First-error-only reporting; combinator `.context` never recursed.
6. No `check_schema`/negative-instance tests.
7. Code expecting `default:` to be applied by plain validation.
8. Error messages built by parsing `.message` strings instead of fields.
