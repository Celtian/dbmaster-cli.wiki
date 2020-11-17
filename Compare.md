# Compare

There are table definitions which are internally stored in yaml file. Which look like this.

```yaml
- name: integer_field
  order: 0
  type: int
  range:
    min: 0
    max: 32
  default: 0
- name: float_field
  order: 1
  type: float
  default: 0.5
- name: string_field
  order: 2
  type: string
  default: 'default text'
```

This command loads these files and compares this table definitions in several different points of view.

## Column

If you want to find what columns are in Fifa 16 and Fifa 21. You can use this command.

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode column
```
Output

```terminal
┌────────────────────────────────┬────────┬────────┐
│            (index)             │ fifa16 │ fifa21 │
├────────────────────────────────┼────────┼────────┤
│           countryid            │  true  │  true  │
│        isbannerenabled         │ false  │  true  │
│ iscompetitioncrowdcardsenabled │ false  │  true  │
│  iscompetitionpoleflagenabled  │ false  │  true  │
│   iscompetitionscarfenabled    │ false  │  true  │
│     iswithintransferwindow     │  true  │  true  │
│            leagueid            │  true  │  true  │
│           leaguename           │  true  │  true  │
│        leaguetimeslice         │  true  │  true  │
│           leaguetype           │ false  │  true  │
│             level              │  true  │  true  │
└────────────────────────────────┴────────┴────────┘
```

## Default

## Order

## Range

## Type