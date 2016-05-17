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

