To show how it works, it’s easiest to see with a few examples. Let’s use an example json file as follows:


```json
{
  "file_name": "example.json",
  "number": "5",
  "articles": [
    {
      "name": "watch",
      "price": 208.3,
      "stock": true
    },
    {
      "name": "phone",
      "price": 108.55,
      "stock": false
    }
  ]
}
```	

The examples are done without error handling - just wrap the whole code with a try catch statement.


## Parse


```v
u_json lu_json, lu_article
long ll_i
string ls_string

lu_json = create u_json
try
	lu_json.of_load_file("example.json")
	lu_json.of_get_node("articles").of_get_count() // returns 2
	lu_json.of_get_node("articles").of_get_node(1).of_get_node("name").of_get_value_string() // returns "watch"

	for ll_i = 1 to lu_json.of_get_node("articles").of_get_count()
		lu_article = lu_json.of_get_node("articles").of_get_node(ll_i)
		// loop through articles like that
		messagebox('article name', lu_article.of_get_node('name').of_get_value_string())
	next

	// get a partial JSON string
	ls_string = lu_json.of_get_node("articles").of_get_node(1).of_get_json_string()
	messagebox('partial json', ls_string)
catch (exception ex)
	messagebox('json error', ex.getmessage(), stopsign!)
end try
```


## Generate

This example shows how to create the JSON above.


```v
u_json lu_json, lu_articles_node, lu_article
long ll_i
string ls_name[], ls_string
double ldo_price[]
boolean lbo_stock[]

ls_name = {"watch", "phone"}
ldo_price = {208.3, 108.55}
lbo_stock = {true, false}

lu_json = create u_json
try
	lu_json.of_add_node("file_name").of_set_value("example.json")
	lu_json.of_add_node("number").of_set_value(5)
	lu_articles_node = lu_json.of_add_node("articles")
	
	for ll_i = 1 to upperbound(ls_name)
		lu_article = lu_articles_node.of_add_node()
		lu_article.of_add_node("name").of_set_value(ls_name[ll_i])
		lu_article.of_add_node("price").of_set_value(ldo_price[ll_i])
		lu_article.of_add_node("stock").of_set_value(lbo_stock[ll_i])
	next
	
	ls_string = lu_json.of_get_json_string() // returns the example JSON string
	messagebox('json output', ls_string)
catch (exception le_ex)
	messagebox('json error', le_ex.getmessage(), stopsign!)
end try
```



## Manipulate

There is practicly no limit in JSON manipulation, here some simple examples.


```v
// parse it, change the price of an article and get the JSON String again
lu_json.of_load_string(ls_json)
lu_json.of_get_node("articles").of_get_node(2).of_get_node("price").of_set_value(100.5)
lu_json.of_get_json_string()

// combine all articles from two json files (like the example above)
lu_json1 = of_load_string(ls_json1)
lu_json2 = of_load_string(ls_json2)
for ll_i = 1 to lu_json2.of_get_node("articles").of_get_count()
  lu_json1.of_get_node("articles").of_add_node(lu_json2.of_get_node("articles").of_get_node(ll_i))
next
lu_json1.of_get_json_string() // returns the json with combined articles
```