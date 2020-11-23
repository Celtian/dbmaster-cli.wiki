## Introduction

There are table definitions which are internally stored in yaml file that looks like this:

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

## Arguments

- [from](#supported-versions-of-fifa-soccer)
- [to](#supported-versions-of-fifa-soccer)
- [table](#supported-tables)
- mode
  - column - Is the column present?
  - default - What is the default value of the column?
  - order - What is the correct order of the column?
  - range - What is the range of the integer column?
  - type - What is the correct datatype of the column?

## Examples

There are currentely different examples in this section.  

### Column

If you want to find what columns of table "leagues" are in "fifa16" and "fifa21". You can use this command.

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

### Default

If you want to find what are default values for each column of table "leagues" in "fifa16" and "fifa21". You can use this command.

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode default
```
Output
```terminal
┌────────────────────────────────┬───────────┬────────┬───────┐
│            (index)             │  fifa16   │ fifa21 │ diff  │
├────────────────────────────────┼───────────┼────────┼───────┤
│           countryid            │     1     │   1    │ false │
│        isbannerenabled         │ undefined │   1    │ true  │
│ iscompetitioncrowdcardsenabled │ undefined │   2    │ true  │
│  iscompetitionpoleflagenabled  │ undefined │   0    │ true  │
│   iscompetitionscarfenabled    │ undefined │   0    │ true  │
│     iswithintransferwindow     │     0     │   0    │ false │
│            leagueid            │     1     │   1    │ false │
│           leaguename           │    ''     │   ''   │ false │
│        leaguetimeslice         │     0     │   0    │ false │
│           leaguetype           │ undefined │   0    │ true  │
│             level              │     1     │   1    │ false │
└────────────────────────────────┴───────────┴────────┴───────┘
```

### Order

If you want to find the order of table "leagues" in "fifa16" and "fifa21" is the same. You can use this command.

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode order
```
Output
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

### Range

If you want to find what are ranges for each integer column of table "leagues" in "fifa16" and "fifa21". You can use this command.

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode range
```
Output
```terminal
┌────────────────────────────────┬───────────────────────┬───────────────────────┬───────┐
│            (index)             │        fifa16         │        fifa21         │ diff  │
├────────────────────────────────┼───────────────────────┼───────────────────────┼───────┤
│           countryid            │ { min: 0, max: 255 }  │ { min: 0, max: 255 }  │ false │
│        isbannerenabled         │       undefined       │  { min: 0, max: 2 }   │ true  │
│ iscompetitioncrowdcardsenabled │       undefined       │  { min: 0, max: 2 }   │ true  │
│  iscompetitionpoleflagenabled  │       undefined       │  { min: 0, max: 2 }   │ true  │
│   iscompetitionscarfenabled    │       undefined       │  { min: 0, max: 2 }   │ true  │
│     iswithintransferwindow     │  { min: 0, max: 1 }   │  { min: 0, max: 1 }   │ false │
│            leagueid            │ { min: 1, max: 3000 } │ { min: 1, max: 4000 } │ false │
│           leaguename           │       undefined       │       undefined       │ false │
│        leaguetimeslice         │  { min: 0, max: 35 }  │  { min: 0, max: 35 }  │ false │
│           leaguetype           │       undefined       │  { min: 0, max: 31 }  │ true  │
│             level              │  { min: 1, max: 7 }   │ { min: 1, max: 4000 } │ false │
└────────────────────────────────┴───────────────────────┴───────────────────────┴───────┘
```

### Type

If you want to find what are default values for each column of table "leagues" in "fifa16" and "fifa21". You can use this command.

```terminal
dbmaster compare --from fifa16 --to fifa21 --table leagues --mode type
```
Output
```terminal
┌────────────────────────────────┬───────────┬──────────┬───────┐
│            (index)             │  fifa16   │  fifa21  │ diff  │
├────────────────────────────────┼───────────┼──────────┼───────┤
│           countryid            │   'int'   │  'int'   │ false │
│        isbannerenabled         │ undefined │  'int'   │ true  │
│ iscompetitioncrowdcardsenabled │ undefined │  'int'   │ true  │
│  iscompetitionpoleflagenabled  │ undefined │  'int'   │ true  │
│   iscompetitionscarfenabled    │ undefined │  'int'   │ true  │
│     iswithintransferwindow     │   'int'   │  'int'   │ false │
│            leagueid            │   'int'   │  'int'   │ false │
│           leaguename           │ 'string'  │ 'string' │ false │
│        leaguetimeslice         │   'int'   │  'int'   │ false │
│           leaguetype           │ undefined │  'int'   │ true  │
│             level              │   'int'   │  'int'   │ false │
└────────────────────────────────┴───────────┴──────────┴───────┘
```