# [API] delProvider

**action**:  will delete the specified provider (```name```) from the provider list.

**restrictions**: ```providertype```, ```name``` are both required arguements

**arguments (_required_)**: 
- ```providertype``` --> ```newznab``` or ```torznab```
- ```name```

**response Type**: json

**example call**: 

`http://localhost:8090/api?cmd=delProvider&providertype=newznab&name=MySite&apikey=<apikey>`

**example response**:

```JSON
{
  "success": true,
  "data": "Successfully removed newznab provider MySite"
}
```