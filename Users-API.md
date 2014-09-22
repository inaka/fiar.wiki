1. [Create](#create)

### Create

Create a new User by providing a `username`. 

A `409` status code will be returned in the following cases:
- `username` already exist.

```
POST /users
```

**Input**

| Name | Type | Description |
|------|------|-------------|
| username | string | **Required** **Unique**. Name of the player. |

> **Headers**: 
> ```
> content-type: application/json
> ```

> **Body**:
> ```javascript
> {
>     "username":"Juan"
> }
> ```

**Response**

> **Status**: `200`

> **Body**:
> ```javascript
> {
>     "id":1
>     "username":"Juan"
>     "pass":"0d7d0c0c422f6df6"
>     "created_at":"2014-09-22 16:13:54"
>     "updated_at":"2014-09-22 16:13:54"
> }
> ```