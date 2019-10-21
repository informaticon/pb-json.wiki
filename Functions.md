Most functions return a reference to the current/created node as u_json. This allows to go on from there and make multiple manipulations in one line.

<table>
  <tr>
   <td>Function
   </td>
   <td>Return
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>of_add_node()
   </td>
   <td>u_json
   </td>
   <td>Adds a new array element
   </td>
  </tr>
  <tr>
   <td>of_add_node(u_json au_json)
   </td>
   <td>u_json
   </td>
   <td>Adds au_json as a new array element
   </td>
  </tr>
  <tr>
   <td>of_add_node(string as_key)
   </td>
   <td>u_json
   </td>
   <td>Adds a new object element
   </td>
  </tr>
  <tr>
   <td>of_add_node(string as_key, u_json au_json)
   </td>
   <td>u_json
   </td>
   <td>Adds au_json as a new object element
   </td>
  </tr>
  <tr>
   <td>of_change_key()
   </td>
   <td>-
   </td>
   <td>Changes the key of the current element
   </td>
  </tr>
  <tr>
   <td>of_delete_node(long al_index)
   </td>
   <td>-
   </td>
   <td>Deletes a node (object or array element) with the index al_index
   </td>
  </tr>
  <tr>
   <td>of_delete_node(long as_key)
   </td>
   <td>-
   </td>
   <td>Deletes an object element with by key
   </td>
  </tr>
  <tr>
   <td>of_get_count()
   </td>
   <td>long
   </td>
   <td>Returns the number of elements in an object or array
   </td>
  </tr>
  <tr>
   <td>of_get_json_string()
   </td>
   <td>string
   </td>
   <td>Returns the generated JSON string, starting from the current node
   </td>
  </tr>
  <tr>
   <td>of_get_key()
   </td>
   <td>string
   </td>
   <td>Returns the key of the current node, if it is an object element
   </td>
  </tr>
  <tr>
   <td>of_get_node(long al_index)
   </td>
   <td>u_json
   </td>
   <td>Returns the node of index al_index (position in an object or array)
   </td>
  </tr>
  <tr>
   <td>of_get_node(string as_key)
   </td>
   <td>u_json
   </td>
   <td>Returns the node of as_key (object key)
   </td>
  </tr>
  <tr>
   <td>of_get_parent()
   </td>
   <td>u_json
   </td>
   <td>Returns the parent node (if the current node isn’t root)
   </td>
  </tr>
  <tr>
   <td>of_get_type()
   </td>
   <td>jsonitemtype
   </td>
   <td>Returns the type of the current node
   </td>
  </tr>
  <tr>
   <td>of_get_value_blob()
   </td>
   <td>blob
   </td>
   <td rowspan="7" >Returns the value of the current node, if it isn’t an array or object.
   </td>
  </tr>
  <tr>
   <td>of_get_value_boolean()
   </td>
   <td>boolean
   </td>
  </tr>
  <tr>
   <td>of_get_value_date()
   </td>
   <td>date
   </td>
  </tr>
  <tr>
   <td>of_get_value_datetime()
   </td>
   <td>datetime
   </td>
  </tr>
  <tr>
   <td>of_get_value_number()
   </td>
   <td>number
   </td>
  </tr>
  <tr>
   <td>of_get_value_string()
   </td>
   <td>string
   </td>
  </tr>
  <tr>
   <td>of_get_value_time()
   </td>
   <td>time
   </td>
  </tr>
  <tr>
   <td>of_key_exists(as_key)
   </td>
   <td>boolean
   </td>
   <td>Returns whether a key with the name as_key exists in the current node
   </td>
  </tr>
  <tr>
   <td>of_load_file(string as_path)
   </td>
   <td>-
   </td>
   <td>Loads a file at as_path and parses it.
   </td>
  </tr>
  <tr>
   <td>of_load_string(string as_json)
   </td>
   <td>-
   </td>
   <td>Loads a JSON string and parses it
   </td>
  </tr>
  <tr>
   <td>of_replace_node(long al_index, u_json au_node)
   </td>
   <td>-
   </td>
   <td>Replaces a node (array, object or value) at al_index with a new one (could be a different type, works recursively)
   </td>
  </tr>
  <tr>
   <td>of_replace_node(string as_key, u_json au_node)
   </td>
   <td>-
   </td>
   <td>Same as above, but finds the node to replace by key instead of index
   </td>
  </tr>
  <tr>
   <td>of_reset()
   </td>
   <td>-
   </td>
   <td>Resets the value of the current node, including all children. The node itself remains as it had been created using of_add_node()
   </td>
  </tr>
  <tr>
   <td>of_save_into_file(string as_filename)
   </td>
   <td>-
   </td>
   <td>Generates the JSON and writes it to a file located in as_filename
   </td>
  </tr>
  <tr>
   <td>of_set_value(boolean abo_value)
   </td>
   <td>-
   </td>
   <td rowspan="3" >Sets the value of the current node.
   </td>
  </tr>
  <tr>
   <td>of_set_value(double ado_value)
   </td>
   <td>-
   </td>
  </tr>
  <tr>
   <td>of_set_value(string as_value)
   </td>
   <td>-
   </td>
  </tr>
  <tr>
   <td>of_set_value_null()
   </td>
   <td>-
   </td>
   <td>Sets the value of the current node to NULL
   </td>
  </tr>
</table>

A more detailed documentation of the functions can be found as comments in the code.