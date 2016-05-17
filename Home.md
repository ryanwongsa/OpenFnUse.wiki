# How to use OpenFn With ODK and SalesForce

## Sample JSON Data Received by OpenFn
```json
{
  "token": "",
  "formVersion": "",
  "formId": "odk_form_id",
  "data": [
    {
      "date":"2016-05-11",
      "list_of_letters":["a","b","c","d","e","f"]
      }
    ],
  "content": "record"
}
```

### Structure of JSON Data

Below is the extracted data from the ODK form.
```json
"data": [
    {
      "date":"2016-05-11",
      "list_of_letters":["a","b","c"]
      }
    ]
```
>Fields with similar structure to `date` are types from ODK such as *text*, *date*, *integer*, *select_one*.

>Fields with similar structure to `list_of_letters` is obtained from the *select_multiple* type in ODK.

The structure is similar to directories on a computer.

Left of the `:` represents the name of the file / folder. Right of the `:` represents the contents of the file or folder.

Square brackets `[ ]` on the right of `:` can be treated as contents of a folder.

While quotations `" "` are treated as contents of a file.

Example using the above extracted data:
```
\data\ (folder)
    date (file) -> "2016-05-11" (contents)
    \list_of_letters\ (folder)
        0 (file) -> "a"
        1 (file) -> "b"
        2 (file) -> "c"
```
NOTE: `"list_of_letters":["a","b","c"]` is equivalent to `"list_of_letters":["0":"a","1":"b","2":"c"]`


## OpenFn Language Structure
```javascript
each(
    dataPath("data[*]"),
        create("Object__c", fields(
            field("RecordTypeID","012345"),
            field("Date__c", dataValue("date"))
            ...
        ))
)
```

### dataPath(path)
In the above example `dataPath("data[*]")` means the function is looking in the folder *\data\* which contains the *date* file and *list_of_letters* folder.

Suppose we used `dataPath("data[*].list_of_letters[*]")`, then we would be looking in the folder *\list_of_letters\* which contains the *0*, *1* and *2* files and not *date* file.

### create(Object,fields(...))
In the above example the "Object__c" represents the Object in **Salesforce** where you want the data to be stored.

### field(a,b)
The `a` component within `field` represents *API Name* within *Salesforce* where the data needs to be stored in. In **Salesforce** the *API Name* usually ends with *__c*.
The `b` component within `field` represents where the data is coming from. This can be hardcoded, from the ODK data or a mixture of both.
##### Hardcoded Version
`field("RecordTypeID","012345")` inserts "012345" into "RecordTypeID" in Salesforce.
##### ODK Version
`field("Date__c", dataValue("date"))` inserts the contents of "date" from ODK into "Date__c" in Salesforce.
##### Custom Version
```javascript
field(Object,function(state){return ...})
```
In order to make customised data stored in **Salesforce** a `function` needs to be created. The above code shows the general structure where `return` is sends to data to be stored in the **Salesforce** Object.

In the next Section the focus is on making custom return fields and the conversion of **ODK** fields to **Salesforce** fields.





