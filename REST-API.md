<h1 id="-reports">Reports</h1>

## update

<a id="opIdupdate"></a>

`PUT /report`

*update report*

> Body parameter

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ReportDTO](#schemareportdto)|true|none|

> Example responses

> 200 Response

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|updated report|[ReportDTO](#schemareportdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Report not found|None|

<h3 id="update-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## create

<a id="opIdcreate"></a>

`POST /report`

*create report*

> Body parameter

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ReportDTO](#schemareportdto)|true|none|

> Example responses

> 200 Response

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|created report|[ReportDTO](#schemareportdto)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Report exists|None|

<h3 id="create-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## read

<a id="opIdread"></a>

`GET /report/{reportId}`

*find report*

<h3 id="read-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|reportId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="read-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find report|[ReportDTO](#schemareportdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Report not found|None|

<h3 id="read-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## delete

<a id="opIddelete"></a>

`DELETE /report/{reportId}`

*delete report*

<h3 id="delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|reportId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}
```

<h3 id="delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|deleted report|[ReportDTO](#schemareportdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Report not found|None|

<h3 id="delete-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## readAllReportsByOwner

<a id="opIdreadAllReportsByOwner"></a>

`GET /report/owner`

*read all reports by owner*

<h3 id="readallreportsbyowner-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ownerId|query|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "reportId": 0,
    "ownerId": 0,
    "petId": 0,
    "reportPhoto": "string",
    "pathToFileReportPhoto": "string",
    "feedingReport": "string",
    "generalReport": "string",
    "behaviorReport": "string",
    "reportDate": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="readallreportsbyowner-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find all reports by owner|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Owner not found|None|

<h3 id="readallreportsbyowner-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ReportDTO](#schemareportdto)]|false|none|none|
|» Report|[ReportDTO](#schemareportdto)|false|none|none|
|»» reportId|integer(int64)|false|none|none|
|»» ownerId|integer(int64)|false|none|none|
|»» petId|integer(int64)|false|none|none|
|»» reportPhoto|string(byte)|false|none|none|
|»» pathToFileReportPhoto|string|false|none|none|
|»» feedingReport|string|false|none|none|
|»» generalReport|string|false|none|none|
|»» behaviorReport|string|false|none|none|
|»» reportDate|string(date-time)|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="-pets">Pets</h1>

## readAll

<a id="opIdreadAll"></a>

`GET /pet`

*find all pets*

> Example responses

> 200 Response

```json
[
  {
    "petId": 0,
    "name": "string",
    "breed": "string",
    "weight": 0,
    "age": 0,
    "dateOfBirth": "2019-08-24T14:15:22Z",
    "photo": "string",
    "filePathPetPhoto": "string",
    "description": "string",
    "specialNeeds": "string"
  }
]
```

<h3 id="readall-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find all pets|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pets not found|None|

<h3 id="readall-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[PetDTO](#schemapetdto)]|false|none|none|
|» Pet|[PetDTO](#schemapetdto)|false|none|none|
|»» petId|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|»» breed|string|false|none|none|
|»» weight|number(float)|false|none|none|
|»» age|integer(int32)|false|none|none|
|»» dateOfBirth|string(date-time)|false|none|none|
|»» photo|string(byte)|false|none|none|
|»» filePathPetPhoto|string|false|none|none|
|»» description|string|false|none|none|
|»» specialNeeds|string|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## update_1

<a id="opIdupdate_1"></a>

`PUT /pet`

*update pet*

> Body parameter

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="update_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PetDTO](#schemapetdto)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="update_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|updated pet|[PetDTO](#schemapetdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|None|

<h3 id="update_1-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## create_1

<a id="opIdcreate_1"></a>

`POST /pet`

*create pet*

> Body parameter

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="create_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[PetDTO](#schemapetdto)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="create_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|created pets|[PetDTO](#schemapetdto)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Pet exists|None|

<h3 id="create_1-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## read_1

<a id="opIdread_1"></a>

`GET /pet/{petId}`

*found pet*

<h3 id="read_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|petId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="read_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|found pet|[PetDTO](#schemapetdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|None|

<h3 id="read_1-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## uploadPetPhoto

<a id="opIduploadPetPhoto"></a>

`POST /pet/{petId}`

*upload pet photo*

> Body parameter

```yaml
file: string

```

<h3 id="uploadpetphoto-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|petId|path|integer(int64)|true|none|
|body|body|object|false|none|
|» file|body|string(binary)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="uploadpetphoto-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|pet photo uploaded|[PetDTO](#schemapetdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pets not found|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|error saving photo|None|

<h3 id="uploadpetphoto-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## delete_1

<a id="opIddelete_1"></a>

`DELETE /pet/{petId}`

*delete pet*

<h3 id="delete_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|petId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="delete_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|deleted pet|[PetDTO](#schemapetdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Pet not found|None|

<h3 id="delete_1-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## getPetPage

<a id="opIdgetPetPage"></a>

`GET /pet/all`

*view five pets*

<h3 id="getpetpage-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|pageNum|query|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}
```

<h3 id="getpetpage-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find five pets|[PetDTO](#schemapetdto)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="-owners">Owners</h1>

## update_2

<a id="opIdupdate_2"></a>

`PUT /owner`

*update owner*

<h3 id="update_2-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ownerDTO|query|[OwnerDTO](#schemaownerdto)|true|none|

> Example responses

> 200 Response

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}
```

<h3 id="update_2-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|updated owner|[OwnerDTO](#schemaownerdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|owner not found|None|

<h3 id="update_2-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## create_2

<a id="opIdcreate_2"></a>

`POST /owner`

*create owner*

> Body parameter

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}
```

<h3 id="create_2-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[OwnerDTO](#schemaownerdto)|true|none|

> Example responses

> 200 Response

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}
```

<h3 id="create_2-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|created owner|[OwnerDTO](#schemaownerdto)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Owner exists|None|

<h3 id="create_2-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## update_3

<a id="opIdupdate_3"></a>

`PUT /contact`

*update owner contact*

> Body parameter

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}
```

<h3 id="update_3-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ContactDTO](#schemacontactdto)|true|none|

> Example responses

> 200 Response

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}
```

<h3 id="update_3-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|updated owner contact|[ContactDTO](#schemacontactdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Owner contact not found|None|

<h3 id="update_3-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## create_3

<a id="opIdcreate_3"></a>

`POST /contact`

*create contact*

> Body parameter

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}
```

<h3 id="create_3-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ContactDTO](#schemacontactdto)|true|none|

> Example responses

> 200 Response

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}
```

<h3 id="create_3-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|created contact for owner|[ContactDTO](#schemacontactdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Owner not found|None|

<h3 id="create_3-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## read_2

<a id="opIdread_2"></a>

`GET /owner/{ownerId}`

*find owner*

<h3 id="read_2-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ownerId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}
```

<h3 id="read_2-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find owner|[OwnerDTO](#schemaownerdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|owner not found|None|

<h3 id="read_2-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## delete_2

<a id="opIddelete_2"></a>

`DELETE /owner/{ownerId}`

*delete owner*

<h3 id="delete_2-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ownerId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}
```

<h3 id="delete_2-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|deleted owner|[OwnerDTO](#schemaownerdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Owner not found|None|

<h3 id="delete_2-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## read_3

<a id="opIdread_3"></a>

`GET /contact/{contactId}`

*find owner contact*

<h3 id="read_3-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|contactId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}
```

<h3 id="read_3-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|find owners contact|[ContactDTO](#schemacontactdto)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Owner contact not found|None|

<h3 id="read_3-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="-adoption-request-controller">adoption-request-controller</h1>

## readAll_1

<a id="opIdreadAll_1"></a>

`GET /adoptionRequest`

> Example responses

> 200 Response

<h3 id="readall_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="readall_1-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[AdoptionRequest](#schemaadoptionrequest)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» ownerID|integer(int64)|false|none|none|
|» petId|integer(int64)|false|none|none|
|» photo|string(byte)|false|none|none|
|» status|string|false|none|none|
|» pathToFile|string|false|none|none|
|» additionalInfo|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|OPEN|
|status|TRIAL_PERIOD|
|status|FINISHED|
|status|CLOSED|

<aside class="success">
This operation does not require authentication
</aside>

## update_4

<a id="opIdupdate_4"></a>

`PUT /adoptionRequest`

<h3 id="update_4-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|adoptionRequestDTO|query|[AdoptionRequestDTO](#schemaadoptionrequestdto)|true|none|

> Example responses

> 200 Response

<h3 id="update_4-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[AdoptionRequestDTO](#schemaadoptionrequestdto)|

<aside class="success">
This operation does not require authentication
</aside>

## create_4

<a id="opIdcreate_4"></a>

`POST /adoptionRequest`

> Body parameter

```json
{
  "id": 0,
  "ownerId": 0,
  "petId": 0,
  "photoAdoptionRequest": "string",
  "pathToFilePhotoAdoptionRequest": "string",
  "additionalInfo": "string",
  "status": "string"
}
```

<h3 id="create_4-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[AdoptionRequestDTO](#schemaadoptionrequestdto)|true|none|

> Example responses

> 200 Response

<h3 id="create_4-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[AdoptionRequestDTO](#schemaadoptionrequestdto)|

<aside class="success">
This operation does not require authentication
</aside>

## read_4

<a id="opIdread_4"></a>

`GET /adoptionRequest/{id}`

<h3 id="read_4-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int64)|true|none|

> Example responses

> 200 Response

<h3 id="read_4-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[AdoptionRequestDTO](#schemaadoptionrequestdto)|

<aside class="success">
This operation does not require authentication
</aside>

## delete_3

<a id="opIddelete_3"></a>

`DELETE /adoptionRequest/{id}`

<h3 id="delete_3-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int64)|true|none|

> Example responses

> 200 Response

<h3 id="delete_3-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[AdoptionRequestDTO](#schemaadoptionrequestdto)|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_ReportDTO">ReportDTO</h2>
<!-- backwards compatibility -->
<a id="schemareportdto"></a>
<a id="schema_ReportDTO"></a>
<a id="tocSreportdto"></a>
<a id="tocsreportdto"></a>

```json
{
  "reportId": 0,
  "ownerId": 0,
  "petId": 0,
  "reportPhoto": "string",
  "pathToFileReportPhoto": "string",
  "feedingReport": "string",
  "generalReport": "string",
  "behaviorReport": "string",
  "reportDate": "2019-08-24T14:15:22Z"
}

```

Report

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|reportId|integer(int64)|false|none|none|
|ownerId|integer(int64)|false|none|none|
|petId|integer(int64)|false|none|none|
|reportPhoto|string(byte)|false|none|none|
|pathToFileReportPhoto|string|false|none|none|
|feedingReport|string|false|none|none|
|generalReport|string|false|none|none|
|behaviorReport|string|false|none|none|
|reportDate|string(date-time)|false|none|none|

<h2 id="tocS_PetDTO">PetDTO</h2>
<!-- backwards compatibility -->
<a id="schemapetdto"></a>
<a id="schema_PetDTO"></a>
<a id="tocSpetdto"></a>
<a id="tocspetdto"></a>

```json
{
  "petId": 0,
  "name": "string",
  "breed": "string",
  "weight": 0,
  "age": 0,
  "dateOfBirth": "2019-08-24T14:15:22Z",
  "photo": "string",
  "filePathPetPhoto": "string",
  "description": "string",
  "specialNeeds": "string"
}

```

Pet

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|petId|integer(int64)|false|none|none|
|name|string|false|none|none|
|breed|string|false|none|none|
|weight|number(float)|false|none|none|
|age|integer(int32)|false|none|none|
|dateOfBirth|string(date-time)|false|none|none|
|photo|string(byte)|false|none|none|
|filePathPetPhoto|string|false|none|none|
|description|string|false|none|none|
|specialNeeds|string|false|none|none|

<h2 id="tocS_ContactDTO">ContactDTO</h2>
<!-- backwards compatibility -->
<a id="schemacontactdto"></a>
<a id="schema_ContactDTO"></a>
<a id="tocScontactdto"></a>
<a id="tocscontactdto"></a>

```json
{
  "contactId": 0,
  "phone": 0,
  "email": "string",
  "address": "string",
  "comment": "string"
}

```

Contact

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|contactId|integer(int64)|false|none|none|
|phone|integer(int64)|false|none|none|
|email|string|false|none|none|
|address|string|false|none|none|
|comment|string|false|none|none|

<h2 id="tocS_OwnerDTO">OwnerDTO</h2>
<!-- backwards compatibility -->
<a id="schemaownerdto"></a>
<a id="schema_OwnerDTO"></a>
<a id="tocSownerdto"></a>
<a id="tocsownerdto"></a>

```json
{
  "ownerId": 0,
  "firstName": "string",
  "lastName": "string",
  "middleName": "string",
  "contactDTO": {
    "contactId": 0,
    "phone": 0,
    "email": "string",
    "address": "string",
    "comment": "string"
  },
  "status": "AWAITING_CONFIRMATION"
}

```

Owner

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|ownerId|integer(int64)|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|middleName|string|false|none|none|
|contactDTO|[ContactDTO](#schemacontactdto)|false|none|none|
|status|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|AWAITING_CONFIRMATION|
|status|REGISTERED|
|status|ON_PROBATION_PERIOD|

<h2 id="tocS_AdoptionRequestDTO">AdoptionRequestDTO</h2>
<!-- backwards compatibility -->
<a id="schemaadoptionrequestdto"></a>
<a id="schema_AdoptionRequestDTO"></a>
<a id="tocSadoptionrequestdto"></a>
<a id="tocsadoptionrequestdto"></a>

```json
{
  "id": 0,
  "ownerId": 0,
  "petId": 0,
  "photoAdoptionRequest": "string",
  "pathToFilePhotoAdoptionRequest": "string",
  "additionalInfo": "string",
  "status": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|ownerId|integer(int64)|false|none|none|
|petId|integer(int64)|false|none|none|
|photoAdoptionRequest|string(byte)|false|none|none|
|pathToFilePhotoAdoptionRequest|string|false|none|none|
|additionalInfo|string|false|none|none|
|status|string|false|none|none|

<h2 id="tocS_AdoptionRequest">AdoptionRequest</h2>
<!-- backwards compatibility -->
<a id="schemaadoptionrequest"></a>
<a id="schema_AdoptionRequest"></a>
<a id="tocSadoptionrequest"></a>
<a id="tocsadoptionrequest"></a>

```json
{
  "id": 0,
  "ownerID": 0,
  "petId": 0,
  "photo": "string",
  "status": "OPEN",
  "pathToFile": "string",
  "additionalInfo": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|ownerID|integer(int64)|false|none|none|
|petId|integer(int64)|false|none|none|
|photo|string(byte)|false|none|none|
|status|string|false|none|none|
|pathToFile|string|false|none|none|
|additionalInfo|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|OPEN|
|status|TRIAL_PERIOD|
|status|FINISHED|
|status|CLOSED|