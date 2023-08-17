**Base Url** : `http://your-domain.com`

**Endpoint** : `/api/equivalence-v1-complex/query1?source_system=system_2&target_system=system_1`

**Method** : `GET`

**Auth required** : Yes. Check [this](#security)

**Body required**: Not

In this example we are getting all the equivalences from **system_2** to **system_1**

| key                  | Value | Explanation |
|:--------------------- | ----------- | ------------- |
| source_system     | system_2      | system in which the fields are known |
| target_system      | system_1      | system in which fields are not known |

**Response**:

```
{
    "gender": {
        "0": "M",
        "1": "F"
    },
    "custom_code": {
        "100": "01"
    },
    "document_type": {
        "AAA": "1000",
        "BBB": "1001",
        "CCC": "1002"
    }
}
```