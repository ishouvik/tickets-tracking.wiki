Create categories for Tickets or issues. Every category **has many** `TicketItem`.

## Resource Information
| | |
|:---|:---:|
| Response formats | JSON |
| Requires authentication? | Yes |


## Usage TL;DR

### GET /tickets/categories/
Get a list of all categories

---

### POST /tickets/categories/
Create new category

***Attributes***:
- `ticket_category[name]`:`string`
- `ticket_category[slug]`:`string`
- `ticket_category[description]`:`text`

---

### GET /tickets/categories/:slug
Category show page

---

### PATCH /tickets/categories/:slug
Update category

***Attributes***:
- `ticket_category[name]`:`string`
- `ticket_category[slug]`:`string`
- `ticket_category[description]`:`text`

---

### DELETE /tickets/categories/:slug
Delete category