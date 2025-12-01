``` mermaid
erDiagram

    USER ||--o{ ORGANIZATION : owns
    USER }o--o{ ORGANIZATION_USER : member_of
    ORGANIZATION }o--o{ ORGANIZATION_USER : has_users

    ORGANIZATION ||--o{ PROJECT : has

    PROJECT ||--o{ TOKEN_GROUP : has
    TOKEN_GROUP ||--o{ TOKEN : contains

    PROJECT ||--o{ COMPONENT : has
    COMPONENT ||--o{ COMPONENT_VARIANT : has

    ORGANIZATION_USER ||--o{ ORG_ROLE_PERM : has_permission


    USER {
        uuid id PK
        string name
        string email
        string password
        timestamp createdAt
    }

    ORGANIZATION {
        uuid id PK
        uuid ownerId FK
        string name
        string description
        timestamp createdAt
    }

    ORGANIZATION_USER {
        uuid id PK
        uuid organizationId FK
        uuid userId FK
        string permission FK
        timestamp createdAt
    }

    ORG_ROLE_PERM {
        string permission PK
    }

    PROJECT {
        uuid id PK
        uuid organizationId FK
        string name
        string slug
        string description
        timestamp createdAt
    }

    TOKEN_GROUP {
        uuid id PK
        uuid projectId FK
        string name
        string type FK
        timestamp createdAt
    }

    TOKEN_GROUP_TYPE {
        string type PK
    }

    TOKEN {
        uuid id PK
        uuid tokenGroupId FK
        string name
        string value
        string type
        timestamp createdAt
    }

    COMPONENT {
        uuid id PK
        uuid projectId FK
        string name
        string description
        string docsUrl
        timestamp createdAt
    }

    COMPONENT_VARIANT {
        uuid id PK
        uuid componentId FK
        string name
        string description
        string previewImageUrl
        timestamp createdAt
    }

```

---

# 🌐 REST API Endpoints Documentation (Detailed)

This document provides detailed information on the **REST API endpoints**, including expected parameters and request bodies, based on the provided entity model.

---

## 🧑‍💼 Users

### 1. User Management (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/users` | List all users | N/A | `limit` (int), `offset` (int) | N/A |
| **POST** | `/users` | Create a new user | N/A | N/A | `{ "name": "string", "email": "string", "password": "string" }` |
| **GET** | `/users/:id` | Get a specific user | `id` (UUID) | N/A | N/A |
| **PATCH** | `/users/:id` | Update a user | `id` (UUID) | N/A | `{ "name"?: "string", "email"?: "string" }` |
| **DELETE** | `/users/:id` | Delete a user | `id` (UUID) | N/A | N/A |

### 2. Authentication

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **POST** | `/auth/register` | Register a new account | N/A | N/A | `{ "name": "string", "email": "string", "password": "string" }` |
| **POST** | `/auth/login` | Authenticate a user | N/A | N/A | `{ "email": "string", "password": "string" }` |

---

## 🏢 Organizations

### 1. Organization Management (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/organizations` | List organizations the user can access | N/A | `limit` (int), `offset` (int) | N/A |
| **POST** | `/organizations` | Create a new organization | N/A | N/A | `{ "name": "string", "description": "string" }` |
| **GET** | `/organizations/:id` | Get an organization | `id` (UUID) | N/A | N/A |
| **PATCH** | `/organizations/:id` | Update an organization | `id` (UUID) | N/A | `{ "name"?: "string", "description"?: "string" }` |
| **DELETE** | `/organizations/:id` | Delete an organization | `id` (UUID) | N/A | N/A |

### 2. Organization Ownership

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/organizations/:id/owner` | Get the organization owner | `id` (UUID) | N/A | N/A |
| **PATCH** | `/organizations/:id/owner/:userId` | Transfer ownership | `id` (UUID), `userId` (UUID) | N/A | N/A |

### 3. Organization Members

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/organizations/:id/members` | List members of the organization | `id` (UUID) | N/A | N/A |
| **POST** | `/organizations/:id/members` | Add a user to the organization | `id` (UUID) | N/A | `{ "userId": "uuid", "permission": "string" }` |
| **PATCH** | `/organizations/:id/members/:userId` | Update membership info (e.g., permission) | `id` (UUID), `userId` (UUID) | N/A | `{ "permission": "string" }` |
| **DELETE** | `/organizations/:id/members/:userId` | Remove a user from the organization | `id` (UUID), `userId` (UUID) | N/A | N/A |

### 4. Organization Member Permissions

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/org-permissions` | List available permission types | N/A | N/A | N/A |
| **GET** | `/organizations/:id/members/:userId/permission` | Get a user's permission | `id` (UUID), `userId` (UUID) | N/A | N/A |
| **PATCH** | `/organizations/:id/members/:userId/permission` | Update a member's permission | `id` (UUID), `userId` (UUID) | N/A | `{ "permission": "string" }` |

---

## 📁 Projects

### Project Management (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/organizations/:orgId/projects` | List projects in an organization | `orgId` (UUID) | `limit` (int), `offset` (int) | N/A |
| **POST** | `/organizations/:orgId/projects` | Create a project | `orgId` (UUID) | N/A | `{ "name": "string", "slug": "string", "description": "string" }` |
| **GET** | `/projects/:id` | Get a project | `id` (UUID) | N/A | N/A |
| **PATCH** | `/projects/:id` | Update a project | `id` (UUID) | N/A | `{ "name"?: "string", "slug"?: "string", "description"?: "string" }` |
| **DELETE** | `/projects/:id` | Delete a project | `id` (UUID) | N/A | N/A |

---

## 🎨 Token System

### 1. Token Groups (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/projects/:projectId/token-groups` | List token groups | `projectId` (UUID) | N/A | N/A |
| **POST** | `/projects/:projectId/token-groups` | Create a token group | `projectId` (UUID) | N/A | `{ "name": "string", "type": "string" (from \`TOKEN_GROUP_TYPE\`) }` |
| **GET** | `/token-groups/:id` | Get a token group | `id` (UUID) | N/A | N/A |
| **PATCH** | `/token-groups/:id` | Update a token group | `id` (UUID) | N/A | `{ "name"?: "string", "type"?: "string" }` |
| **DELETE** | `/token-groups/:id` | Delete a token group | `id` (UUID) | N/A | N/A |

### 2. Token Group Types (Enum)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/token-group-types` | List allowed token group types | N/A | N/A | N/A |

### 3. Tokens (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/token-groups/:groupId/tokens` | List tokens in a group | `groupId` (UUID) | N/A | N/A |
| **POST** | `/token-groups/:groupId/tokens` | Create a token | `groupId` (UUID) | N/A | `{ "name": "string", "value": "string", "type": "string" }` |
| **GET** | `/tokens/:id` | Get a token | `id` (UUID) | N/A | N/A |
| **PATCH** | `/tokens/:id` | Update a token | `id` (UUID) | N/A | `{ "name"?: "string", "value"?: "string", "type"?: "string" }` |
| **DELETE** | `/tokens/:id` | Delete a token | `id` (UUID) | N/A | N/A |

---

## 🧩 Components

### 1. Component Management (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/projects/:projectId/components` | List components in a project | `projectId` (UUID) | N/A | N/A |
| **POST** | `/projects/:projectId/components` | Create a component | `projectId` (UUID) | N/A | `{ "name": "string", "description": "string", "docsUrl": "string" }` |
| **GET** | `/components/:id` | Get a component | `id` (UUID) | N/A | N/A |
| **PATCH** | `/components/:id` | Update a component | `id` (UUID) | N/A | `{ "name"?: "string", "description"?: "string", "docsUrl"?: "string" }` |
| **DELETE** | `/components/:id` | Delete a component | `id` (UUID) | N/A | N/A |

### 2. Component Variants (CRUD)

| Method | Endpoint | Description | Path Params | Query Params | Request Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/components/:componentId/variants` | List variants | `componentId` (UUID) | N/A | N/A |
| **POST** | `/components/:componentId/variants` | Create a variant | `componentId` (UUID) | N/A | `{ "name": "string", "description": "string", "previewImageUrl": "string" }` |
| **GET** | `/variants/:id` | Get a variant | `id` (UUID) | N/A | N/A |
| **PATCH** | `/variants/:id` | Update a variant | `id` (UUID) | N/A | `{ "name"?: "string", "description"?: "string", "previewImageUrl"?: "string" }` |
| **DELETE** | `/variants/:id` | Delete a variant | `id` (UUID) | N/A | N/A |
