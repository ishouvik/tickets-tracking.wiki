# Description
Create categories for Tickets or issues. Every category has many categories

# Usage TL;DR

| Path | Method | Params | Description |
|:----:|:------:|:------:|:------------|
| `/` |  GET  | - | Get a list of all categories |
| `/` |  POST | `name`:`string`, `slug`:`string`, `description`:`text` | Create new category |
|  `/:slug`  | - | GET | Get one category |
| `/:slug` | PATCH | `name`:`string`, `slug`:`string`, `description`:`text` | Update Category |
| `/:slug` | DELETE | - | Delete category |