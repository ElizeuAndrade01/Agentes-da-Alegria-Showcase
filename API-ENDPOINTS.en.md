# 📡 API Endpoint Examples

Below are some examples of the core requests and responses (Postman outputs) to demonstrate the API's data structure and behavior.

---

### 1. Create User (Volunteer)

Route responsible for registering new users on the platform.

**`POST`** `/registeredUser`

**Body (Request):**

```json
{
  "firstName": "João",
  "lastName": "Silva",
  "username": "joaosilva123",
  "email": "joaosilva@email.com",
  "typeAccount": "Volunteer",
  "profile": {
    
  },
  "passwordData": {
    "password": "senhanova123"
  }
}

```

**Response (201 Created):**

```json
{
    "user": {
        "idUser": 3,
        "firstName": "João",
        "lastName": "Silva",
        "username": "joaosilva123        ",
        "email": "joaosilva@email.com",
        "typeAccount": "Volunteer",
        "publicIdUser": "8e67440f-8679-4c2b-87fd-47659ee31208",
        "updatedAt": "2026-08-26T23:30:41.175Z",
        "createdAt": "2026-08-26T23:30:41.175Z"
    },
    "message": "Usuário criado com sucesso!"
}

```

### 2. Fetch Comment Tree (Nested)

Demonstration of the polymorphic comment system. Notice the "Matryoshka" (nested) structure within the `replies` array and the use of `publicId` to mask internal database IDs.

**`GET`** `/discussionElement/comments/61c74591-6cad-454a-9344-9791b90e9c0d`

**Response (200 OK):**

```json
[
    {
        "idReplyComment": 1,
        "publicIdReply": "61c74591-6cad-454a-9344-9791b90e9c0d",
        "authorId": "fee7a7d8-982a-4a1f-8eeb-a293c2ffe497",
        "replyCommentText": "Respondendo o Tópico",
        "replyCommentTargetId": null,
        "topicSubjectTargetId": "fe7e6421-fbd3-4e26-857a-cdcc3a726f27",
        "createdAt": "2025-07-31T18:40:36.511Z",
        "updatedAt": "2025-07-31T18:40:36.511Z",
        "replies": [
            {
                "idReplyComment": 2,
                "publicIdReply": "9e19e740-4cb9-4329-a139-1320a062cd74",
                "authorId": "fee7a7d8-982a-4a1f-8eeb-a293c2ffe497",
                "replyCommentText": "Primeiro comentario em outro comentario",
                "replyCommentTargetId": "61c74591-6cad-454a-9344-9791b90e9c0d",
                "topicSubjectTargetId": null,
                "createdAt": "2025-07-31T18:42:15.746Z",
                "updatedAt": "2025-07-31T18:42:15.746Z"
            }
        ],
        "author": {
            "publicIdUser": "fee7a7d8-982a-4a1f-8eeb-a293c2ffe497",
            "firstName": "Elizeu",
            "lastName": "Feitosa"
        }
    }
]

```

---

⬅️ **[3. Architecture & Database](./ARCHITECTURE.en.md)** | 🏠 **[Back to Home](./README.en.md)**