**User**

| Name | Datatype |
| - | - |
| id | id (primary) |
| user_name | string (unique) |
| first_name | string |
| last_name | string |
| email | string (unique) |
| password | string |
| read_receipts_on | boolean |

**Chat**

| Name | Datatype |
| - | - |
| id | id (primary) |
| name | string (nullable) |
| is_group | boolean |

**Message**

| Name | Datatype |
| - | - |
| id | id (primary) |
| user_id | id (foreign) |
| chat_id | id (foreign) |
| timestamp | datetime |
| content | string |

**Reaction Message**

| Name | Datatype |
| - | - |
| message_id | id (primary) (foreign) |
| user_id | id (primary) (foreign) |
| reaction_id | id (foreign) |

**Reaction**

| Name | Datatype |
| - | - |
| id | id (primary) |
| alias | string |

**Reaction in Chat**

| Name | Datatype |
| - | - |
| chat_id | id (primary) (foreign) |
| reaction_id | id (primary) (foreign) |

**File Message**

| Name | Datatype |
| - | - |
| id | id (primary) |
| user_id | id (foreign) |
| chat_id | id (foreign) |
| timestamp | datetime |
| file_type | string |

**User in Chat**

| Name | Datatype |
| - | - |
| chat_id | id (primary) (foreign) |
| user_id | id (primary) (foreign) |
| nickname | string (nullable) |
| active | boolean |
| last_read_message_id | id (foreign) |
| last_read_timestamp | datetime |
| read_receipts_on | boolean |

**Deleted**

| Name | Datatype |
| - | - |
| user_id | id (primary) (foreign) |
| message_id | id (primary) (foreign) |