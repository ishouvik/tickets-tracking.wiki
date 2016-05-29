# Description
Create categories for Tickets or issues. Every category **has many** `TicketItem`

# Usage TL;DR

| Path | Method | Params | Description |
|:----:|:------:|:------:|:------------|
| `/tickets/categories/` |  GET  | - | Get a list of all categories |
| `/tickets/categories/` |  POST | `ticket_category[name]`:`string`<br /> `ticket_category[slug]`:`string`<br /> `ticket_category[description]`:`text` | Create new category |
|  `/tickets/categories/:slug` | GET | - | Get one category |
| `/tickets/categories/:slug` | PATCH | `ticket_category[name]`:`string`<br /> `ticket_category[slug]`:`string`<br /> `ticket_category[description]`:`text` | Update Category |
| `/tickets/categories/:slug` | DELETE | - | Delete category |