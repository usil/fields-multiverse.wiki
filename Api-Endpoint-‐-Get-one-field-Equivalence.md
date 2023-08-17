## Get the equivalences of one field

**Base Url** : `{{BASE_URL}}`

**Endpoint** : `/api/equivalences-v1?filters[base_field_name][$eq]=gender&filters[base_field_value][$eq]=male`

**Method** : `GET`

**Auth required** : Yes. Check [this](#security)

**Body required**: Not

In this example we are getting the equivalences of field called **gender** with value **male**

| key                  | Value | Explanation |
|:--------------------- | ----------- | ------------- |
| filters[base_field_name][$eq]     | gender      | base_field_name equal "gender" |
| filters[base_field_value][$eq]      | male      | base_field_value equal "male" |

**Response**

```
{
    "data": [
        {
            "id": 1,
            "attributes": {
                "base_field_name": "gender",
                "base_field_value": "male",
                "description": null,
                "system1_value": "M",
                "system2_value": "0",
                "system3_value": "MA",
                "system4_value": null,
                "system5_value": null,
                "system6_value": null,
                "system7_value": null,
                "system8_value": null,
                "system9_value": null,
                "system10_value": null,
                "createdAt": "2023-07-03T01:15:52.191Z",
                "updatedAt": "2023-07-03T01:15:56.182Z",
                "publishedAt": "2023-07-03T01:15:56.171Z"
            }
        }
    ],
    "meta": {
        "pagination": {
            "page": 1,
            "pageSize": 25,
            "pageCount": 1,
            "total": 1
        }
    }
}
```