## Introduction

Before you want to convert FIFA, you have to reduce "playernames" and "dcplayernames" tables. Size of "playernames" and  "dcplayernames" is always a big limitation that need to be solved.

## Arguments

- fifa - version of target fifa
- input - input folder with tables
- output - output folder (different than input)
- mode
  - minimize
  - remove-unused

## Examples

### Minimize

If you want to remove "holes" (if there are some present) in playernames and "dcplayernames" table, run this command.

```terminal
dbmaster playername 
  --fifa fifa21 
  --input 'C:\Users\username\Desktop\fifa21' 
  --output 'C:\Users\username\Desktop\fifa21_converted' 
  --mode minimize
```
Output
```terminal
┌───────────────┬────────────────────────────┬────────────────────────────┐
│    (index)    │           before           │           after            │
├───────────────┼────────────────────────────┼────────────────────────────┤
│  playernames  │  { min: 100, max: 30000 }  │   { min: 0, max: 29000 }   │
│ dcplayernames │ { min: 44100, max: 45000 } │ { min: 44000, max: 44000 } │
└───────────────┴────────────────────────────┴────────────────────────────┘
```
This table shows you minimal and maximal values of ids before and after run this command.

### Remove unused

If you want to remove unused values in the tables "playernames" and "dcplayernames", run this command

```terminal
dbmaster playername 
  --fifa fifa21 
  --input 'C:\Users\username\Desktop\fifa21' 
  --output 'C:\Users\username\Desktop\fifa21_converted' 
  --mode remove-unused
```
Output
```
┌───────────────┬────────┬───────┐
│    (index)    │ before │ after │
├───────────────┼────────┼───────┤
│  playernames  │ 34055  │ 24726 │
│ dcplayernames │  1849  │ 1800  │
│      all      │ 35904  │ 26526 │
└───────────────┴────────┴───────┘
```

THis table shows you counts of values in each table befora and after run this command.