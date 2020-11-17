# Compare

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

## Column

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode column
```

```terminal
┌────────────────────────────────┬───────────┬────────┬───────┐
│            (index)             │  fifa16   │ fifa21 │ diff  │
├────────────────────────────────┼───────────┼────────┼───────┤
│           countryid            │     0     │   0    │ false │
│        isbannerenabled         │ undefined │   5    │ true  │
│ iscompetitioncrowdcardsenabled │ undefined │   8    │ true  │
│  iscompetitionpoleflagenabled  │ undefined │   7    │ true  │
│   iscompetitionscarfenabled    │ undefined │   4    │ true  │
│     iswithintransferwindow     │     5     │   10   │ true  │
│            leagueid            │     3     │   6    │ true  │
│           leaguename           │     1     │   1    │ false │
│        leaguetimeslice         │     4     │   9    │ true  │
│           leaguetype           │ undefined │   2    │ true  │
│             level              │     2     │   3    │ true  │
└────────────────────────────────┴───────────┴────────┴───────┘
```

## Default

## Order

## Range

## Type