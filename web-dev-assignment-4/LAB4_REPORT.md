# Web Development III — Lab Assignment 4
## Secure Connect and Communication Platform

**Student:** Chandra Prakash Mishra  
**Roll No.:** 2501010311  
**Course:** Web Development III — Unit 4

### Aim
To develop a secure Node.js backend that demonstrates authentication, authorization, protected resource management, real-time communication and event-driven logging.

### Objectives
- Implement signup and login using bcrypt password hashing.
- Issue and verify JWT access tokens.
- Restrict selected endpoints using role-based access control.
- Implement owner-scoped CRUD operations for notes.
- Enable real-time chat using Socket.IO.
- Use Node.js EventEmitter to log selected application events.

### System Modules
1. **Authentication:** Signup validates required fields and stores a bcrypt hash through the User model. Login verifies the supplied password and issues a signed JWT.
2. **Authorization:** JWT middleware verifies the bearer token. Role middleware checks the role required by an endpoint.
3. **Notes API:** Authenticated users can create, list, update and delete their own notes. Database filters enforce note ownership.
4. **Real-time chat:** Socket.IO accepts chat messages and broadcasts validated messages to connected clients.
5. **Event logging:** EventEmitter logs successful login and note-creation events.

### API Summary
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/signup` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/protected` | Verify authenticated access |
| GET | `/api/admin` | Verify admin-only access |
| POST | `/api/notes` | Create a note |
| GET | `/api/notes` | Read the current user's notes |
| PUT | `/api/notes/:id` | Update an owned note |
| DELETE | `/api/notes/:id` | Delete an owned note |

### Test Cases and Expected Results
| Test | Expected result |
|---|---|
| Signup with valid fields | HTTP 201 and JWT returned |
| Signup with missing fields | HTTP 400 |
| Signup with duplicate email | HTTP 409 |
| Login with valid credentials | HTTP 200 and JWT returned |
| Login with invalid credentials | HTTP 401 |
| Access protected endpoint without token | HTTP 401 |
| Access admin endpoint as normal user | HTTP 403 |
| Create note with valid token | HTTP 201 |
| Read notes with valid token | HTTP 200; only own notes returned |
| Update another user's note | HTTP 404 |
| Delete another user's note | HTTP 404 |
| Send valid Socket.IO message | Message broadcast to connected clients |
| Successful login or note creation | Corresponding event printed in server terminal |

**Testing note:** These are the expected outcomes and a test plan. Run the application with a configured MongoDB database and execute the included Postman collection to capture actual output screenshots before submission.

### Security Measures
- Passwords are hashed using bcrypt with a work factor of 10.
- JWT secret is supplied through environment variables.
- Public signup cannot assign an administrator role.
- Protected routes require a valid bearer token.
- Notes are queried and modified using both note ID and authenticated owner ID.
- Note updates whitelist permitted fields.
- JSON request size and chat message length are limited.

### Conclusion
The application brings together JWT authentication, RBAC, owner-scoped database operations, Socket.IO messaging and event-driven logging in a modular Express application. It demonstrates key backend concepts from Web Development III Unit 4.
