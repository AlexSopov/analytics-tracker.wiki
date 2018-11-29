### Errors
*404* - NOT FOUND on not valid URI <br>
*400* - On not valid request body <br>
*500* - Server fail (code error, DB connection, etc) <br>

### Error sub-codes
API can specify sub-codes of bad requests. Table of content:

| Code | Description |
|---|:---|
| 1001  |  Specified project doesn't exist |
| 1002  |  Event type is not supported |
| 1101  |  JSON parsing failed |
| 1102  |  Required property not found |
| 1103  |  Unexpected type of property value |
| 1104  |  Unexpected length property value |
| 1105  |  Unexpected value of property |
| 1106  |  Specified property is not supported |

### Error response
Each of sub-code is followed with message describing error on response. For example: 
```JSON
Status code: 400
{
    "code": 1001,
    "message": "Project \"acme2\" does not exist."
}
```

```JSON
Status code: 400
{
    "code": 1102,
    "message": "Required requests property \"event\" not found."
}
```

