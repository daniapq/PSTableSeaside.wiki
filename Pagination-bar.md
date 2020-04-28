The pagination bar is an option to display the rows of your tables divided into pages.

## Disable pagination bar

If you want to disable the pagination bar, you need to add the following attribute with the following value:

```
ExampleTable new
  headers: self headers;
  listObject: self contacts;
  tableId: 'example-table';
  limitPerPage: 2;
  disablePagination: true.
```

By default, the pagination bar is not disabled

## Change options of pagination bar

The class contains the option **limitPageShowed:** if you want to customize your pagination bar. The **limitPageShowed:** option allows you to limit the number of button pages displayed in your pagination bar.

```
ExampleTable new
  headers: self headers;
  listObject: self contacts;
  tableId: 'example-table';
  limitPerPage: 2;
  limitPageShowed: 3.
```

The given value shows only three buttons in your table, apart from the button of the current page. If you have more than four pages, the pagination bar will cycle through the buttons according to the current page.