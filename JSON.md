AFoundation framework provides 4 entities to describe
## Usage

```Swift
let jsonString = JsonValue("Some String")
let jsonNumber = JsonValue.number(1)
```

JsonObject
```Swift
var jsonObject = JsonObject()
jsonObject.setString("It is some string", for: "someString")
jsonObject.setNumber(5, for: "someNumber")
jsonObject.setBoolean(true, for: "someBoolean")
```

### References
[Website | json.org](https://www.json.org)  
[IETF | The JavaScript Object Notation (JSON) Data Interchange Format](https://tools.ietf.org/html/rfc7159)  
[ECMA | The JSON data interchange syntax](https://www.ecma-international.org/publications-and-standards/standards/ecma-404/)  