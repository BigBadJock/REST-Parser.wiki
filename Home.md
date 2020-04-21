Welcome to the REST-Parser wiki!



# Filters
Services that support $filter SHOULD support the following minimal set of operations.

| **Operator**	| **Description**	| **Example** |
|--|--|--|
|**Comparison Operators**| | |
|eq	|Equal	|city[eq]=Redmond|
|ne	|Not equal	|city[ne]=London|
|gt	|Greater than	|price[gt]=20|
|ge	|Greater than or equal	|price[ge]=10|
|lt	|Less than	|price[lt]=20|
|le	|Less than or equal	|price[le]=100|
|contains| contains the value| surname[contains]=Mac|
|**Logical Operators**|	|	|
|and	|Logical and	|price[le]=200&price[gt]=3.5|
|or	|Logical or	|price[le]=3.5&filterOperator=OR&price[gt]=200|
|not	|Logical negation	|filterOperator=NOTnot price le 3.5|
|**Grouping Operators**	|	| |
|( )	|Precedence grouping	|(priority[eq]=1&filterOperator=OR&city[eq]=Redmond)&price[gt}=100|

### request examples

```
GET /items?surname[eq]smith
```


# Sorting

## Request examples

```
GET /items?$sort_by=surname
GET /items?$sort_by[asc]=surname
GET /items?$sort_by[desc]=surname
GET /items?$sort_by[asc]=surname&sort_by[desc]=firstname
```

# Pagination
## Standard

### Request

`GET /items?$page=2&$pageSize=10`

### Result


```
{
    "data" : [
        {  data item 1 with all relevant fields    },
        {  data item 2   },
        ...
        {  data item 10 }
    ],
    "paging":  {
        "previous":  "http://api.example.com/items/$page=1&$pageSize=10", 
        "next":  "http://api.example.com/items/$page=3&$pageSize=10",
        "page": 2
    }
}
```

## Recordset count
 Developers who want to know the full number of records across all pages, MAY include the query parameter $count=true to tell the server to include the count of items in the response.

### Request

`GET /items?$page=2&$pageSize=10&$count=true`

### Result


```
{
    "data" : [
        {  data item 1 with all relevant fields    },
        {  data item 2   },
        ...
        {  data item 10 }
    ],
    "paging":  {
        "previous":  "http://api.example.com/items/$page=1&$pageSize=10&$count=true", 
        "next":  "http://api.example.com/items/$page=3&$pageSize=10&$count=true",
        "page": 2,
        "pageCount":5,
        "recordCount": 45
    }
}
```

# Putting it all together

```
GET /items?surname[contains]=Smi&hometown[eq]=Edinburgh&$sort_by[asc]=surname&sort_by[desc]=firstname&$page=1&$pageSize=10
```


