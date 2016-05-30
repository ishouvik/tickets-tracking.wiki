Create categories for Tickets or issues. Every category **has many** `TicketItem`.

## Resource Information
| | |
|:---|:---:|
| Response formats | JSON |
| Requires User authentication? | Yes |


## Resource Attributes
| Attribute | Type | Validation |
|:----------|:----:|:----------:|
|  ticket_category[name] |  STRING | REQUIRED |
|  ticket_category[slug] |  STRING | REQUIRED |
|  ticket_category[description] |  STRING | OPTIONAL |

## Usage TL;DR

### GET /tickets/categories/
Get a list of all categories

#### Example response
```json
[
  {
    "ticket_category": {
      "id": 3,
      "name": "Example Category 2",
      "slug": "example-category-2",
      "description": "Some description",
      "updated_at": "2016-05-24T17:50:58.507Z",
      "created_at": "2016-05-24T17:50:58.507Z"
    }
  },
  {
    "ticket_category": {
      "id": 4,
      "name": "Example Category 3",
      "slug": "example-category-3",
      "description": "Some description",
      "updated_at": "2016-05-26T12:44:33.348Z",
      "created_at": "2016-05-26T12:44:33.348Z"
    }
  }
]
```

---

### POST /tickets/categories/
Create new category

---

### GET /tickets/categories/:slug
Category show page

---

### PATCH /tickets/categories/:slug
Update category

---

### DELETE /tickets/categories/:slug
Delete category