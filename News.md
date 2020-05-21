#  **News**

| route prefix |
| ------------ |
| */news* |

- [**News**](#news)
- [**Tag**](#tag)

##  **News**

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

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get one news | */get* | POST |
| Get full news list | */list* | POST |
| Get events | */events* | POST |
| Get news for slider | */slider* | POST |
| Get news by tag | */byTag* | POST |
| Get news by optional tags | */events* | POST |

### Queries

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
  "news": ["Object"],
}
```

#### Get events
```json
#Response
{
  "finded": "Boolean",
  "news": ["Object"],
}
```

#### Get news for slider
```json
#Response
{
  "finded": "Boolean",
  "news": ["Object"],
}
```

#### Get news by tag
```json
#Request
{
  "tag": "String",
}
```
```json
#Response
{
  "finded": "Boolean",
  "news": ["Object"],
}
```

#### Get news by optional tags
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


##  **Tag**

### Object
```
{
  "_id": "ObjectId",
  "name": "String",
}
```

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get tags | */tags* | POST |

### Queries

#### Get tags
```json
#Response
{
  "finded": "Boolean",
  "tags": ["Object"],
}
```