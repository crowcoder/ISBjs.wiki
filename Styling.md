The Isb constructor parameter has several fields for styling the UI. All generated elements can be assigned a css class or classes. Additionally, the generated `<select>` and `<option>` elements can be assigned an arbitrary number of attributes.

Observe the configuration passed to the Isb constructor and an example of the resulting dom elements (the class names and class values are the same to make it easy to determine the class name/class value mapping):
```
            isb = new com.contrivedexample.isbjs.Isb({
                "listClass": "listClass",
                "listItemClass": "listItemClass",
                "andOrLiClass": "andOrLiClass",				
                "propSelClass": "propSelClass",
				"propSelOptClass": "propSelOptClass",
                "operSelClass": "operSelClass",
                "andOrSelClass": "andOrSelClass",
                "btnClass": "btnClass",
                "valueInputClass": "valueInputClass",
                "valueInputErrClass": "valueInputErrClass",
                "propSelAttributes": [
                    { "attr_Name": "MyAttr1", "attrValue": "aOne" },
                    { "attr_Name": "MyAttr2", "attrValue": "aTwo" }
                ],
				"propSelOptAttributes": [
                    { "attr_Name": "data-toggle", "attrValue": "foo" },
                    { "attr_Name": "data-role", "attrValue": "superman" }
                ],                
                "divName": "content",
                "ulName": "srchUL",
				"langmap": langmap,                
                "ignoreCase" : true
            });
```