If you want to create a table you need to select the type of table that you want to use.
There are two types of tables to create with PSTableSeaside:

* A Ordered Dictionary table
* A Ordered Collection table

## Implement a Collection Table

If you want to use this type of table, you need to inherit from class **PSTableCollectionComponent**. I will take as example the following table:

```
PSTableCollectionComponent subclass: #ExampleTable
	instanceVariableNames: ''
	classVariableNames: ''
	package: 'ExamplePackage'
```


## Implement a Dictionary Table

If you want to use this type of table, you need to inherit from class **PSTableDictionaryComponent**. I will take as example the following table:

```
PSTableDictionaryComponent subclass: #ExampleTable
	instanceVariableNames: ''
	classVariableNames: ''
	package: 'ExamplePackage'
```

## Overriden methods

You need to override the method **render:with:** if you want to show the rows of your table. An example is the following code:

```
render: html with: anObject
   "Render object on html"

   anObject do: [ :content |
      html mdlTableCell nonNumerical; with: content.
   ].
```

Now, you can create a table with the following variables and values ​​if you want to render your table on your page

```
ExampleTable new
  headers: self headers;
  listObject: self contacts;
  tableId: 'example-table';
  limitPerPage: 2.
```
## Explaining the variables

There are four important variables that you need to assign a value if you want render your table correctly:

* The **headers:** option allows assigning the headers of the table.
* The **listObject:** option give the list of elements that you want to show in you table.
* The **tableId:** option give the ID of table (It's required if you want to use all functionalities of your table).
* The **limitPerPage:** option  allows you to limit the number of rows per page in your table.
