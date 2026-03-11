## How to Run -- 

# Install dependencies
npm install

# Set up database (using Docker)
docker-compose up -d

# Or manually set up PostgreSQL and run:
npm run start:dev

# Access API at: http://localhost:3000/api
# Access Swagger docs at: http://localhost:3000/api/docs

# Run tests
npm test

## API Endpoints:
 #Authentication:
   . POST /api/auth/login - Login with username/password
   
 #Tasks (Protected)   
     GET /api/tasks - Get all tasks (paginated)

    GET /api/tasks/:id - Get task by ID

    POST /api/tasks - Create new task

    PATCH /api/tasks/:id - Update task

    DELETE /api/tasks/:id - Soft delete task
    


    Key Features Implemented:

1.Complete CRUD Operations with soft delete

2.JWT Authentication with dummy users

3.PostgreSQL Integration using TypeORM

4.Pagination support for GET /tasks

5.Request Validation using class-validator

6.Swagger API Documentation at /api/docs

7.TypeScript throughout with interfaces and types

8.Error Handling with proper HTTP exceptions

9.Constants for messages and status codes

10.Optimized Database Queries with indexes

11.Unit Tests for CRUD operations

12.Docker Support for easy deployment
