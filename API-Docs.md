*Note: Porybox's API, as well as these docs, are still in development. If you are building something that depends on the Porybox API, please keep in mind that some of the endpoints might change in a backwards-incompatible manner before the API is considered stable. We plan to stabilize the first version of the API at some point in the near future, after which there should be almost no breaking changes for that version.*

---

# API Docs

## Boxes

----
### Create a box

* **URI**: POST /api/v1/box
  
*  **Data Params**

   **Required:**
 
   `name=string`: The name of the box. Must be a non-empty string no more than 300 characters long.

   **Optional:**
 
   * `description=[string]`: A description for the box. Defaults to `''` (the empty string) if not provided. If provided, must be a non-empty string no more than 1000 characters long.

   * `visibility=[string]`: The visibility of the box. If not provided, defaults to the authenticated user's `defaultBoxVisibility` preference. Must be one of `listed`, `unlisted`

* **Success Response:**

```
201 Created

{
  "id": "0123456789abcdef0123456789abcdef",
  "name": "My Box",
  "description": "",
  "visibility": "listed",
  "contents": [],
  "owner": "porybox_api_tester",
  "createdAt": "2016-07-07T03:39:11.663Z",
  "updatedAt": "2016-07-07T03:39:11.663Z"
}
```

### Retrieve a box

* **URI**: GET /api/v1/box/*id*
  
*  **URL Params**

   **Required:**
 
   `id=string`: The ID of the box. This is a 32-character hexadecimal string.

   **Optional:**
 
   * `pokemonFields=[string]`: A comma-separated list of fields that can be used to filter the properties of the Pokémon in the box. This can be used to reduce the response size if you only care about specific properties of the Pokémon in the box. If this parameter is omitted, all fields are returned in the response.

* **Success Response:**

```
200 OK

{
  "id": "0123456789abcdef0123456789abcdef",
  "name": "My Box",
  "description": "",
  "contents": [
    {
      "id": "fedcba9876543210fedcba9876543210",
      "dexNo": 279,
      "owner": "porybox_api_tester",
      ...
    },
    {
      "id": "deadbeefdeadbeefdeadbeefdeadbeef",
      "dexNo": 241,
      "owner": "porybox_api_tester",
      ...
    }
  ],
  "owner": "porybox_api_tester",
  "createdAt": "2016-07-07T03:39:11.663Z",
  "updatedAt": "2016-07-07T03:39:11.663Z"
}
```

### Get a list of boxes belonging to a user

* **URI**: GET /api/v1/user/*username*/boxes

   **Note:** The `contents` property of the boxes returned from this endpoint will be empty. To retrieve the contents of a particular box, fetch it by ID.

* **Success Response:**

```
200 OK

[
  {
    "id": "0123456789abcdef0123456789abcdef",
    "name": "My Box",
    "description": "",
    "contents": [],
    "owner": "porybox_api_tester",
    "createdAt": "2016-07-07T03:39:11.663Z",
    "updatedAt": "2016-07-07T03:39:11.663Z"
  },
  {
    "id": "b1ab1ab1ab1ab1ab1ab1ab1ab1ab1ab1",
    "name": "Another box",
    "description": "",
    "contents": [],
    "owner": "porybox_api_tester",
    "createdAt": "2016-07-07T03:39:11.663Z",
    "updatedAt": "2016-07-07T03:39:11.663Z"
  }
]
```