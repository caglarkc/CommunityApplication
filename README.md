# CommunityApplication (Topluluk)

A university community platform monorepo containing a Node.js microservices backend (`topluluk_backend`) and a Flutter client project scaffold (`topluluk_app`).

## Architecture & Tech Stack

The backend is organized into three Express microservices that share common middleware, database connections, logging, and an event bus:

- **Auth Service** (`topluluk_backend/services/auth-service`, port `16040`): User registration, login, JWT access/refresh token management, Redis-backed sessions and device tracking, email verification, and Swagger API docs (`/api-docs`).
- **Community Create Service** (`topluluk_backend/services/community-create-service`, port `16041`): Community creation workflow with multipart document/image handling (`presidentDocument`, `communityLogo`, `coverPhoto`) and inter-service RPC over RabbitMQ.
- **Upload Service** (`topluluk_backend/services/upload-service`, port `16042`): Image optimization (Sharp) and PDF/image upload management backed by Firebase Storage, with rate limiting and Helmet security headers.
- **Shared Module** (`topluluk_backend/shared`): MongoDB/Mongoose and Redis configuration, RabbitMQ (`amqplib`) topic-exchange event bus, JWT/session/device services, custom error classes, and Winston logging.

**Technologies:**
- **Backend:** Node.js (>= 18), Express 4, MongoDB (Mongoose), Redis, RabbitMQ (`amqplib`), JWT, bcrypt, Nodemailer, Multer, Sharp, Firebase Admin SDK, Swagger, Winston, Jest
- **Client Scaffold:** Flutter / Dart (`sdk: ^3.5.3`, `http`, `flutter_secure_storage`, `shared_preferences`, `device_info_plus`, `file_picker`, `image_picker`)

## Project Structure

```text
CommunityApplication/
├── topluluk_app/                        # Flutter application scaffold (platform targets, pubspec.yaml, tests)
└── topluluk_backend/                    # Node.js microservices backend
    ├── docs/                            # Backend architecture & service documentation
    ├── services/
    │   ├── auth-service/                # Authentication & session microservice (port 16040)
    │   ├── community-create-service/    # Community creation microservice (port 16041)
    │   └── upload-service/              # File upload & image processing microservice (port 16042)
    ├── shared/                          # Shared DB, Redis, RabbitMQ event bus, middlewares, utils
    ├── package.json                     # Monorepo scripts for installing & running services
    └── test-firebase.js                 # Firebase Storage connectivity check script
```

> **Note:** `topluluk_app` currently contains the Flutter configuration, platform folders, and starter widget test; the `lib/` application source files and local Firebase config files (such as `config/firebase.js`) are not committed in this repository.

## API Overview

### Auth Service (`http://localhost:16040`)
- `GET /` — Service status
- `GET /api-docs` — Swagger UI documentation
- `POST /api/v1/auth/register` — Register a new user
- `POST /api/v1/auth/login` — Authenticate user and create session
- `POST /api/v1/auth/check` — Check authentication state
- `POST /api/v1/auth/validate` — Validate access token
- `POST /api/v1/auth/refresh` — Refresh access token
- `POST /api/v1/auth/logout` — Revoke session and log out
- `GET /api/v1/auth/session` — Retrieve active session info
- `POST /api/v1/auth/send-verification-email` — Send email verification code
- `POST /api/v1/auth/verify-email` — Verify email with code

### Community Create Service (`http://localhost:16041`)
- `GET /` — Service status
- `GET /health` — Health check
- `POST /api/v1/community-create/create` — Create a community with multipart file fields (`presidentDocument`, `communityLogo`, `coverPhoto`)

### Upload Service (`http://localhost:16042`)
- `GET /` — Service status
- `GET /health` — Health check (including Firebase bucket check)
- `GET /info` — Supported formats, limits, and endpoints
- `POST /api/v1/upload/images` — Upload and optimize images (JPEG, PNG, WebP; max 10 MB, 10 files)
- `POST /api/v1/upload/pdf` — Upload PDF documents
- `POST /api/v1/upload/get-files` — List files by community and category
- `DELETE /api/v1/upload/delete-file` — Delete a stored file

## Getting Started

### Prerequisites
- Node.js `>= 18.0.0` and npm `>= 8.0.0`
- MongoDB
- Redis
- RabbitMQ
- Firebase Storage project and local `config/firebase.js` configuration (expected by `upload-service` and `test-firebase.js`)

### Installation

Install root, shared, and microservice dependencies:

```bash
cd topluluk_backend
npm install
npm run setup
cd shared && npm install && cd ..
```

### Environment Variables

Create a `.env` file in `topluluk_backend/` (and/or inside individual service directories). Variables referenced in the codebase include:

```env
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB_NAME=topluluk_db
TEST_MONGODB_URI=mongodb://localhost:27017
TEST_MONGODB_DB_NAME=topluluk_test_db

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USERNAME=
REDIS_PASSWORD=
REDIS_DB=0

# RabbitMQ Event Bus
RABBITMQ_URL=amqp://localhost:5672

# JWT Secrets
JWT_ACCESS_SECRET=replace-with-access-secret
JWT_REFRESH_SECRET=replace-with-refresh-secret

# Email (Nodemailer)
EMAIL_USER=
EMAIL_PASS=

# Internal Hashing / Role Keys
SECRET_KEY=
ADMIN_SECRET_KEY=
CREATER_SECRET_KEY=
CREATER_EMAIL=
CREATER_PHONE=
CREATER_PASSWORD=
```

### Running the Backend

From `topluluk_backend/`:

```bash
# Run all three microservices concurrently in watch mode
npm run dev

# Start all three microservices without nodemon
npm run start:all

# Run individual services in dev mode
npm run dev:auth
npm run dev:community
npm run dev:upload

# Run service tests
npm run test:auth
npm run test:community
npm run test:upload
```

## Documentation

Additional service and API documentation is available inside `topluluk_backend/`:
- `topluluk_backend/docs/BACKEND_ARCHITECTURE.md`
- `topluluk_backend/AUTH_SERVICE_DOCUMENTATION.md`
- `topluluk_backend/COMMUNITY_CREATE_SERVICE_DOCUMENTATION.md`
- `topluluk_backend/UPLOAD_API_DOCUMENTATION.md`
- `topluluk_backend/SHARED_UTILITIES_DOCUMENTATION.md`
- `topluluk_backend/FRONTEND_DOCUMENTATION.md`

## License

Declared as `MIT` in `topluluk_backend/package.json` (`topluluk_backend/shared/package.json` declares `ISC`).
