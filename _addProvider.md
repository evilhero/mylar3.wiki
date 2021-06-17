# [API] addProvider

**action**:  will add a provider (```name```) into the provider list.

**restrictions**: ```providertype```, ```name```, ```host``` and ```apikey``` are required arguements. Others are optional.

**arguments allowed**: 
- ```providertype``` _(required)_  --> ```newznab``` or ```torznab```
- ```name``` _(required)_
- ```host``` _(required)_
- ```apikey``` _(required)_
- ```uid``` --> is only required for rss utilisation on some indexers. Can be left blank usually.
- ```categories``` --> default is ```7030``` for comics. If requiring multiple categories can be separated by commas.
- ```enabled``` --> default is ```false```. Acceptable values are: ```true```, ```false``` (as per example call, can also be ```enabled``` or ```disabled```)

**response Type**: json

**example call**: 

`http://localhost:8090/api?cmd=addProvider&providertype=newznab&name=MySite&host=https://test.site.com&prov_apikey=something&uid=3711&enabled&apikey=<apikey>`

**example response**:

```JSON
{
  "success": true,
  "data": "Successfully added newznab provider MySite to the provider list"
}
```

