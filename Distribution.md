## Examples

This command can be used in two different ways.

### Distribution in the table

```terminal
dbmaster distribution  --path 'C:\Users\username\Desktop\fifa16' --fifa fifa16 --table leagues
```

```terminal
┌────────────────────────┬───────────────────┬──────────────┬─────────────────────────┬────────────┬──────────────────────────────────┬─────────────┬──────────────────────────┬────────────┐
│        (index)         │ mostFreqIsDefault │ defaultValue │       firstValue        │ firstCount │           secondValue            │ secondCount │        thirdValue        │ thirdCount │
├────────────────────────┼───────────────────┼──────────────┼─────────────────────────┼────────────┼──────────────────────────────────┼─────────────┼──────────────────────────┼────────────┤
│       countryid        │       false       │      1       │           14            │     4      │                0                 │      3      │            18            │     2      │
│       leaguename       │       false       │      ''      │ 'Denmark Superliga (1)' │     1      │ 'Belgium Jupiler Pro League (1)' │      1      │ 'Holland Eredivisie (1)' │     1      │
│         level          │       true        │      1       │            1            │     29     │                2                 │      5      │            4             │     3      │
│        leagueid        │       true        │      1       │            1            │     1      │                4                 │      1      │            10            │     1      │
│    leaguetimeslice     │       false       │      0       │            6            │     9      │                5                 │      8      │            0             │     8      │
│ iswithintransferwindow │       false       │      0       │            1            │     25     │                0                 │     17      │        undefined         │ undefined  │
└────────────────────────┴───────────────────┴──────────────┴─────────────────────────┴────────────┴──────────────────────────────────┴─────────────┴──────────────────────────┴────────────┘
```
### Distribution of specific column

```terminal
dbmaster distribution  --path 'C:\Users\username\Desktop\fifa16' --fifa fifa16 --table leagues --column leaguetimeslice
```

```terminal
┌─────────┬───────┬───────┐
│ (index) │ value │ count │
├─────────┼───────┼───────┤
│    0    │   6   │   9   │
│    1    │   5   │   8   │
│    2    │   0   │   8   │
│    3    │   3   │   6   │
│    4    │   8   │   5   │
│    5    │   4   │   3   │
│    6    │   7   │   2   │
│    7    │   9   │   1   │
└─────────┴───────┴───────┘
```