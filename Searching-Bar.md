The searching bar is an option to filter the rows of your table with a simple filter or the possibility to create your own filter.

## Disable Searching bar

If you want to disable the searching bar, you need to add the following attribute with the following value:

```
ExampleTable new
  headers: self headers;
  listObject: self contacts;
  tableId: 'example-table';
  limitPerPage: 2;
  disableSearching: true.
```

By default, the searching bar is not disabled

## Change filter of your searching bar

By default, there a
If you want to disable the searching bar, you need to add the following attribute with the following value:

```
ExampleTable new
  headers: self headers;
  listObject: self contacts;
  tableId: 'example-table';
  limitPerPage: 2;
  disableSearching: true.
```

By default, the searching bar is not disabled

## Functionality of searching bar

By default, there is a filter for rows. If you want to customize your filter or the default filter does not work, the method shown below must be overwritten:

```
validateFilterOf: anObject
 "Validate the rows that you want to filter in your table"
 | result |
 result := "Some filter here"
 ^ result
```

The method must return a boolean value.