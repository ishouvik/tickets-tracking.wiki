Create categories for Tickets or issues. Every category **has many** `TicketItem`.

## Resource Information
| | |
|:---|:---:|
| Response formats | JSON |
| Requires authentication? | Yes |


## Resource Attributes
| Attribute | Type | Validation |
|:----------|:----:|:----------:|
|  ticket_category[name] |  STRING | REQUIRED |
|  ticket_category[slug] |  STRING | REQUIRED |
|  ticket_category[description] |  STRING | OPTIONAL |

## Usage TL;DR

### GET /tickets/categories/
Get a list of all categories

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