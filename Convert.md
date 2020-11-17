# Convert

## Config file

```yaml
input:
  version: fifa21
  folder: 'C:\Users\username\Desktop\fifa21' # folder containing tables exported by db master

actions: # actions will be called in this order
  - type: extend-contract # extend loans and contracts which are invalid
  - type: append-default # appends default values to new fields

output:
  version: fifa16
  folder: 'C:\Users\username\Desktop\fifa16'
  format: csv # csv or json
```