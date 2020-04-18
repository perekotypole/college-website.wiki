#  **Structure**

| route prefix |
| ------------ |
| */structure* |

- [**Department**](#department)
- [**Commission**](#commission)
- [**Teacher**](#teacher)
- [**Specialty**](#specialty)

##  **Department**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get department | */department* | POST |
| Get departments | */departments* | POST |
| Create department | */department/create* | POST |


### Object
```
{
  "_id": "ObjectId",
  "name": "String",
  "description": "String",
  "leader": "ObjectId",
  "specialties": ["ObjectId"],
}
```

### JSON Schema

#### Create department
```json
#Request
{
  "name": "String",
  "description": "String",
  "leader": "ObjectId",
  "specialties": ["ObjectId"],
}
```
```json
#Response
{
  "created": "Boolean",
  "department": "Object",
}
```
#### Get department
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
  "department": "Object",
}
```
#### Get departments
```json
#Response
{
  "finded": "Boolean",
  "departments": ["Object"],
}
```

##  **Commission**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get commission| */commission* | POST |
| Get commissions| */commissions* | POST |
| Create commission| */commission/create* | POST |

### Object
```
{
  "_id": "ObjectId",
  "name": "String",
  "description": "String",
  "leader": "ObjectId",
  "members": ["ObjectId"],
}
```

### JSON Schema

#### Create commission
```json
#Request
{
  "name": "String",
  "description": "String",
  "leader": "ObjectId",
  "members": ["ObjectId"],
}
```
```json
#Response
{
  "created": "Boolean",
  "commission": "Object",
}
```
#### Get commission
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
  "commission": "Object",
}
```
#### Get commissions
```json
#Response
{
  "finded": "Boolean",
  "commissions": ["Object"],
}
```

##  **Teacher**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get teacher| */teacher* | POST |
| Get teachers| */teacher* | POST |
| Create teacher| */teacher/create* | POST |

### Object
```
{
  "_id": "ObjectId",
  "name": "String",
  "work": ["String"],
  "administration": "Boolean",
  "commission": "ObjectId",
  "contacts": "Map",
  "achievement": ["String"],
  "image": "ObjectId",
}
```

### JSON Schema

#### Create teacher
```json
#Request
{
  "name": "String",
  "work": ["String"],
  "administration": "Boolean",
  "commission": "ObjectId",
  "contacts": "Map",
  "achievement": ["String"],
  "image": "ObjectId",
}
```
```json
#Response
{
  "created": "Boolean",
  "teacher": "Object",
}
```
#### Get teacher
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
  "teacher": "Object",
}
```
#### Get teachers
```json
#Response
{
  "finded": "Boolean",
  "teachers": ["Object"],
}
```

##  **Specialty**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get specialty| */specialty* | POST |
| Get specialties| */specialties* | POST |
| Create specialty| */specialty/create* | POST |

### Object
```
{
  "_id": "ObjectId",
  "code": "String",
  "name": "String",
  "department": "ObjectId",
  "qualification": "String",
  "terms": {
    "full": "Number",
    "basic": "Number",
  },
  "forms": {
    "fulltime": "Boolean",
    "external": "Boolean",
  },
  "professions": ["String"],
  "description": "String",
}
```

### JSON Schema

#### Create specialty
```json
#Request
{
  "code": "String",
  "name": "String",
  "department": "ObjectId",
  "qualification": "String",
  "terms": {
    "full": "Number",
    "basic": "Number",
  },
  "forms": {
    "fulltime": "Boolean",
    "external": "Boolean",
  },
  "professions": ["String"],
  "description": "String",
}
```
```json
#Response
{
  "created": "Boolean",
  "specialty": "Object",
}
```
#### Get specialty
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
  "specialty": "Object",
}
```
#### Get specialties
```json
#Response
{
  "finded": "Boolean",
  "specialties": ["Object"],
}
```