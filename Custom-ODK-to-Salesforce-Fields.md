# Functions

As highlighted in the previous section the general structure of creating custom return data uses the following code.
```javascript
field(Object,function(state){return ...})
```

We know that `field("Date__c", dataValue("date"))` takes the *date* field in **ODK** and sends it to the *Date__c* in **Salesforce**. An equivalent version of this using `function` is: 
```javascript
field("Date__c", function(state){return dataValue("date")(state)})
```
> NOTE: Within a `function` it is important to include `(state)` after `dataValue(...)`

## Sample Uses of Functions

### Replace characters
```javascript
field("Date__c",function(state){return dataValue("date")(state).replace(/-/g,"*")})
```
The following code replaces all occurrences of `-` within the *date* (**ODK**) with `*` and sends it to the *Date__c* in **Salesforce**
> i.e "2016-02-15" (ODK) -> "2016\*02\*15" (Salesforce)

### Combine text
```javascript
field("subject__c",function(state){return dataValue("date")(state).replace(/-/g,"*")+" from "+ dataValue("name")(state)})
```
The following code does the same as the replace characters method above but also concatenates the *name* field from **ODK** with it and includes " from " between the two fields and stores this within *subject__c* in **Salesforce**.
>i.e "2016-02-15" (ODK date) and "Bob" (ODK name) -> "2016\*02\*15 from Bob" (Salesforce subject__c)


### Conditional Changes to Text (If Statements) 

```javascript
field("check__c", function(state) { return ((dataValue("check")(state)==="yes")?"true":"false")}),
```
Suppose a `select_one` field called *check* was created in **ODK** with the options "yes" or "no". Instead of storing "yes" or "no" in **Salesforce** you wanted to store "true" or "false". The above code would store in **Salesforce** "true" if "yes" and "false" if "no".
> "yes" (ODK) -> "true"  (Salesforce)

> "no"  (ODK) -> "false" (Salesforce)

The general structure for these type of statements is:
```javascript
function(state) { return (<Condition>)?<Output if Condition is Met>:<Output if Condition is NOT Met>)
```

### Select_multiple (ODK) to Multipicklist (Salesforce)


# Merge
```javascript
each(
    merge(dataPath("data[*].list_of_letters[*]"), fields(
        field("parentId", function(state) { return state.references[state.references.length-1].id}),
        field("date", dataValue("$.data[*].date")),
    )),
    create("Object__c", fields(
        field("id", dataValue("parentId")),
        field("Date__c", dataValue("date"))
      
    ))
)
```
`merge` allows for all items from the `dataPath` have access to the same fields.

```javascript
field("parentId", function(state) { return state.references[state.references.length-1].id}),
```
In the above example `parentId` is obtained from the first record ID made by **OpenFn**. Each of the items in *list_of_letters* will now have access to the same `parentId` and can use it in the same method as the **ODK method**.

```javascript
field("date", dataValue("$.data[*].date")),
```
This example uses `$` to use to specify the dataPath within the fields. i.e it takes *date* from `data[*]` and not `data[*].list_of_letters[*]` 