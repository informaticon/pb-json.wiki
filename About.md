JSON handling in PowerBuilder is fine to handle relational data, as long as it comes in the format defined by Appeon. But often, we need to work with data from an external interface, that’s where u_json comes in handy: You can parse, manipulate and/or generate all JSON files with the same object, in a true object oriented way.

## Code Style
u_json is coded according to the coding guidelines of Informaticon. As PowerBuilder is case insensitive, we only use lower case letters in the snake case practise.

## How it works
u_json works with it’s own JSON structure. When a file is parsed, it will be completely parsed with jsonparser and then be availlable in the object oriented way. When a json string is generated, a jsongenerator object will be created from the object structure.

Each array, object or value is considered a node, each node is represented by an u_json object. Array and object nodes contain an array of u_json objects. With this setup, the JSON information can be easily accessed and manipulated using the dot notation (see examples).

## Error handling
Each function in u_json can throw an exception. This makes sure every error message is caught. The message can be derived with exception.getmessage().

