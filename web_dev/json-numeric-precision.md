# JSON numbers and identifiers in web applications

An API response can be valid JSON while still losing precision when parsed by a web client.

```js
const response = '{"id":9007199254740993}';
JSON.parse(response).id === 9007199254740992; // true
```

JavaScript Number cannot represent every integer above 9007199254740991. If the API contract allows it, send identifiers as strings, such as `{"id":"9007199254740993"}`. Keep numeric measurements aligned with the agreed schema; do not blindly quote all numbers.

Formatting raw JSON tokens and parsing values have different guarantees. Check raw input, parsed values, exported files and downstream consumers separately. Spreadsheet viewers may infer numeric types, and structural operations may reject unsafe numbers.

Further reading: [Preserve Large Numbers and Identifiers in JSON](https://bestjson.com/learn/json-large-numbers) explains these tradeoffs with examples.

Disclosure: I am affiliated with BestJSON, the publisher of the linked free guide. Its hosted tools are proprietary and its website includes analytics. This note was prepared with AI assistance.
