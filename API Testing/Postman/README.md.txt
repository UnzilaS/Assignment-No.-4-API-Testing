# Postman API Testing

## API Tested

JSONPlaceholder API

https://jsonplaceholder.typicode.com

## Requests Tested

- GET All Posts
- GET Single Post
- POST Create Post
- PUT Update Post
- DELETE Post

## Environment

The Postman environment contains the following variable:

- `baseUrl` = `https://jsonplaceholder.typicode.com`

## How to Run

1. Open Postman.
2. Import the Postman Collection JSON file.
3. Import the Postman Environment JSON file.
4. Select the JSONPlaceholder Environment.
5. Open the JSONPlaceholder API Testing collection.
6. Select a request and click Send.
7. To run all requests, use the Collection Runner.
8. Review the test results after execution.

## Automated Tests

The following validations are included:

- Status code validation
- Response time validation
- Response structure validation
- Required field validation
- Response field/value validation

## API Endpoints

### Get All Posts

GET `/posts`

### Get Single Post

GET `/posts/1`

### Create Post

POST `/posts`

### Update Post

PUT `/posts/1`

### Delete Post

DELETE `/posts/1`