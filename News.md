#  **News**

| route prefix |
| ------------ |
| */news* |

- [**News**](#news)
- [**Tag**](#tag)

##  **News**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get one news | */* | POST |
| Get full news list | */list* | POST |
| Get events | */events* | POST |
| Get news by tags | */byTags* | POST |
| Create news| */create* | POST |

### Object
```
{
  "_id": "ObjectId",
  "title": "String",
  "mainImage": "ObjectId",
  "description": "String",
  "tagList": ["ObjectId"],
  "publicationDate": "Date",
  "eventDate": "Date",
  "page": "String",
  "imageList": ["ObjectId"],
  "documentList": ["ObjectId"],
  "notification": "Boolean",
}
```

### JSON Schema

#### Get one news
```json
#Request
{
  "id": "String",
}
```
```json
#Response
{
  "finded": "Boolean",
  "news": "Object",
}
```

#### Get full news list
```json
#Response
{
  "finded": "Boolean",
  "news": "Object",
}
```

#### Get events
```json
#Response
{
  "finded": "Boolean",
  "news": "Object",
}
```

#### Get news by tags
```json
#Request
{
  "tags": ["ObjectId"],
}
```
```json
#Response
{
  "finded": "Boolean",
  "news": "Object",
}
```

#### Create news
```json
#Request
{
  "title": "String",
  "mainImage": "ObjectId",
  "description": "String",
  "tagList": ["ObjectId"],
  "publicationDate": "Date",
  "eventDate": "Date",
  "page": "String",
  "imageList": ["ObjectId"],
  "documentList": ["ObjectId"],
  "notification": "Boolean",
}
```
```json
#Response
{
  "created": "Boolean",
  "news": "Object",
}
```

##  **Tag**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get tag | */tag* | POST |
| Get tags | */tags* | POST |
| Create tag | */tag/create* | POST |

### Object
```
{
  "_id": "ObjectId",
  "name": "String",
}
```

### JSON Schema

#### Create tag
```json
#Request
{
  "name": "String",
}
```
```json
#Response
{
  "created": "Boolean",
  "tag": "Object",
}
```
#### Get tag
```json
#Request
{
  "id": "String",
}
```
```json
#Response
{
  "finded": "Boolean",
  "tag": "Object",
}
```
#### Get tags
```json
#Response
{
  "finded": "Boolean",
  "tags": ["Object"],
}
```