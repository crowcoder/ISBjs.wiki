At the very minimum, the following elements and configuration are needed to display and make use of the ISBjs widget:
<ol>
<li>a div or other dom element to contain the button to begin or reset a search</li>
<li>a ul to contain the dynamic search elements</li>
<li>code to instantiate and configure ISBjs</li>
<li>code to add the filters you want to expose to the end user</li>
</ol>
For example:
```    
    <div>
        <div id="content"></div>
        <ul id="srchUL"></ul>
    </div>
````
```
<script>
    var isb;
    window.onload = function(){
        //the constructor takes a configuration object. The minumum properties are divName and srchUL.
        //It is in these dom elements that ISBjs will inject its UI
        isb = new com.contrivedexample.isbjs.Isb({"divName": "content", "ulName": "srchUL"});

        //For each field you want to expose to the end user, add a filter property, providing\
        //the display value, the actual field name to be used in the database query, the data type
        //and nullability. Nullability is only needed for dates that map to nullable DateTime? in
        //.net classes
        isb.addFilterProperty({ "display": "OrderID", "value": "OrderID", "dataType": "number" });
        isb.addFilterProperty({ "display": "CustomerID", "value": "CustomerID", "dataType": "text" });
        isb.addFilterProperty({ "display": "OrderDate", "value": "OrderDate", "dataType": "date", "nullable": true });
        // ... etc.
    }
</script>
```
An example user-generated interface with the preceding minimum configuration might look like:
![Minimum Configuration Example ](http://isb/contrivedexample.com/images/minconfig.PNG)