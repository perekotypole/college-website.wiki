#  **Structure**

| route prefix |
| ------------ |
| */structure* |

[department](github.com/perekotypole/college/wiki/Structure/#commission)

##  **Department**

### Routes
| name | route | type |
| ------------ | ------------ | ------------ |
| Get department | */department* | POST |
| Get departments | */departments* | POST |
| Create department | */department/create* | POST |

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

### JSON Schema

#### Create commission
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
  "commission": "Object",
}
```
#### Get commission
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