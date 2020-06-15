Most functions return a reference to the current/created node as u_json. This allows to go on from there and make multiple manipulations in one line.

**Function**|**Return**|**Description**
:---|:---|:---
of\_add\_node()|u\_json|Adds a new array element
of\_add\_node(u\_json au\_json)|u\_json|Adds au\_json as a new array element
of\_add\_node(string as\_key)|u\_json|Adds a new object element
of\_add\_node(string as\_key, u\_json au\_json)|u\_json|Adds au\_json as a new object element
of\_change\_key()|u\_json|Changes the key of the current element
of\_delete\_node(long al\_index)|u\_json|Deletes a node (object or array element) with the index al\_index
of\_delete\_node(long as\_key)|u\_json|Deletes an object element with by key
of\_get\_count()|long|Returns the number of elements in an object or array
of\_get\_json\_string()|string|Returns the generated JSON string
of\_get\_key()|string|Returns the key of the current node
of\_get\_node(long al\_index)|u\_json|Returns the node of index al\_index (position in an object or array)
of\_get\_node(string as\_key)|u\_json|Returns the node of as\_key (object key)
of\_get\_parent()|u\_json|Returns the parent node (if the current node isn’t root)
of\_get\_type()|jsonitemtype|Returns the type of the current node
of\_get\_value\_blob()|blob|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_boolean()|boolean|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_date()|date|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_datetime()|datetime|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_number()|number|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_string()|string|Returns the value of the current node. Returns NULL if the value is NULL.
of\_get\_value\_time()|time|Returns the value of the current node. Returns NULL if the value is NULL.
of\_key\_exists(as\_key)|boolean|Returns whether a key with the name as\_key exists in the current node
of\_load\_file(string as\_path)|-|Loads a file at as\_path and parses it.
of\_load\_string(string as\_json)|-|Loads a JSON string and parses it
of\_replace\_node(long al\_index, u\_json au\_node)|u\_json|Replaces the node at al\_index with au\_node. Can be used for object and array nodes.
of\_replace\_node(string as\_key, u\_json au\_node)|u\_json|Replaces the node at as\_key with au\_node. Can be used for object nodes.
of\_reset()|u\_json|Resets the value of the current node
of\_save\_into\_file(string as\_filename)|-|Generates the JSON and writes it to a file located in as\_filename
of\_set\_value(boolean abo\_value)|u\_json|Sets the value of the current node. Changes the type to boolean if the current type is undefined, null, string or number. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value(double ado\_value)|u\_json|Sets the value of the current node. Changes the type to number if the current type is undefined, null, string or boolean. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value(string as\_value)|u\_json|Sets the value of the current node. Changes the type to string if the current type is undefined, null, boolean or number. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value(date ada\_value)|u\_json|Sets the value of the current node. Changes the type to string if the current type is undefined, null, boolean or number. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value(datetime adt\_value)|u\_json|Sets the value of the current node. Changes the type to string if the current type is undefined, null, boolean or number. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value(time at\_value)|u\_json|Sets the value of the current node. Changes the type to string if the current type is undefined, null, boolean or number. Changes the type to null if the passed argument is null and the current type is undefined, boolean, string or number.
of\_set\_value\_null()|u\_json|Sets the value of the current node to NULL. Changes the type to null if the current type is undefined, boolean, string or number.

A more detailed documentation of the functions can be found as comments in the code.