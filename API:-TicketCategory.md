# Description
Create categories for Tickets or issues. Every category **has many** `TicketItem`

# Usage TL;DR

| Path | Method | Params | Description |
|:----:|:------:|:------:|:------------|
| `/tickets/categories/` |  GET  | - | Get a list of all categories |
| `/tickets/categories/` |  POST | `name`:`string`, `slug`:`string`, `description`:`text` | Create new category |
|  `/tickets/categories/:slug` | GET | - | Get one category |
| `/tickets/categories/:slug` | PATCH | `name`:`string`, `slug`:`string`, `description`:`text` | Update Category |
| `/tickets/categories/:slug` | DELETE | - | Delete category |