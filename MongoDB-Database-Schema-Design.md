By default, MongoDB auto-generates a unique ObjectId identifier that is assigned to the _id field for a document. This acts as the primary key to uniquely identify the documents.

Deleted documents that have a reference connection in another schema will also be deleted in the documents that reference it; i.e. a deleted post will also be removed from the list of posts of the user who created that post

---

## User
| Key         | Type              | Description |
| ----------- | -----------       | ----------  |
| _id         | string, unique    |         |
| username    | string            |         |
| password    | string            |         |
| posts       | [ObjectId]        | referencing Post schema |

## Post
| Key         | Type              | Description |
| ----------- | -----------       | ----------  |
| _id         | string, unique    |         |
| title       | string            |         |
| text        | string            |         |
| hashTag     | string            |         |
| postedBy    | ObjectId          | referencing User schema |
| likes       | [ObjectId]        | referencing User schema |
| comments    | [ObjectId]        | referencing Comment schema |
| timePosted  | Date              |         |
| edited      | boolean           |         |

## Comment
| Key            | Type             | Description             |
| -----------    | -----------      | ----------              |
| _id            | string, unique   |                         |
| text           | string           |                         |
| userId         | ObjectId         | referencing User schema |
| postId         | ObjectId         | referencing Post schema |
| likes          | [ObjectId]       | referencing User schema |
| timeCommented  | Date             |                         |