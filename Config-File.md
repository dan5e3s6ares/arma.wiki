Name:
* settings.json

Structure:
```json
{
"apisToMock": [
    {"endpoint": "https://petstore.swagger.io/v2/swagger.json"}
],
"functions_to_endpoints": [
    {"function": "get_by_tags", "endpoint": "/pet/findByTags"},
    {"function": "create", "endpoint": "/pet"},
    {"function": "update", "endpoint": "/pet/<int:id>"}
],
"updateOnStart": true,
"UpdateTimeInterval": 60
}
```
