#  **Structure**

| route prefix |
| ------------ |
| */structure* |

- [**Department**](#department)
- [**Commission**](#commission)
- [**Teacher**](#teacher)
- [**Specialty**](#specialty)

##  **Department**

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

##  **Commission**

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

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get commissions| */commissions* | POST |

### Queries

#### Get commissions
```json
#Response
{
  "finded": "Boolean",
  "commissions": ["Object"],
}
```

##  **Teacher**

### Object
```
{
  "_id": "ObjectId",
  "name": "String",
  "work": ["String"],
  "administration": "Boolean",
  "commission": "ObjectId",
  "contacts": {
    "phone": "String",
    "email": "String"
  },
  "achievement": ["String"],
  "photo": "ObjectId",
}
```

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get administration | */admins* | POST |

### Queries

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

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get specialties| */specialties* | POST |

### Queries

#### Get specialties
```json
#Response
{
  "finded": "Boolean",
  "departments": [
    {
      "name": "String",
      "leader": "Object",
      "specialties": ["Object"]
    }
  ],
}
```