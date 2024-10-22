# API Endpoints
1. ## Register

* URL: `/api/register`
* Method: POST
* Description: This endpoint is used to register a new user in the system. It expects user details like name, email, and password.
* Request Body:
`{
  "name": "User",
  "email": "user@example.com",
  "password": "password",
  "password_confirmation": "password"
}
`

* Response:
   * Success (201): Returns a token that can be used for authenticated requests.
`{
  "token": "your-api-token"
}
`




2. ## Login

* Endpoint: `/api/login`
* Method: POST
* Description: This endpoint is used to log in an existing user. Upon successful login, it provides a token for authenticating future requests.
* Request Body:
`{
  "email": "user@example.com",
  "password": "password"
}
`

* Response: 
    * Success (200): Returns a token if the login is successful.
    `{
  "token": "your-api-token"
}
`

* Error (401): If the credentials are invalid.





3. ## Create Task (authenticated):
* Endpoints: /api/tasks
* Method: POST
* Description: This endpoint is used to create a new task. The task can also have associated notes. It requires authentication via the token.
* Request Headers:
  * Authorization: Bearer your-api-token

* Request Body:
`{
    "subject": "Task Subject",
    "description": "Detailed description of the task",
    "start_date": "2024-10-21",
    "due_date": "2024-10-25",
    "status": "New",
    "priority": "High",
    "notes": [
        {
            "subject": "Note 1",
            "note": "Details of the first note"
        },
        {
            "subject": "Note 2",
            "note": "Details of the second note"
        }
    ]
}
`

* Response: 
    * Success (201): A confirmation message after successfully creating the task.

      `{
        "message": "Task created successfully"
      }
      `
    * Error(422): Validation errors if the input data does not meet the criteria. 


## 4. Get all tasks

* Endpoints: `api/tasks`

* Method: GET

* Description: This endpoint is used to retrieve all tasks created by the authenticated user. You can apply filters based on task status, due date, priority, and whether they have associated notes.

* Request Headers:
  * Authorization: Bearer your-api-token

* Request Parameters (Optional filters):
  * **filter[status]**: Filter tasks by their status (New, Incomplete, Complete).
  * **filter[due_date]**: Filter tasks by their due date (YYYY-MM-DD).
  * **filter[priority]**: Filter tasks by their priority (High, Medium, Low).
  * **filter[notes]**: If set to true, returns only tasks that have associated notes.

* Example Request: 
`GET /api/tasks?filter[status]=New&filter[priority]=High
`

* Response: 
  * Success (200): Returns a list of tasks with their associated notes.

  `[
    {
        "id": 1,
        "subject": "Task 1",
        "description": "Description for Task 1",
        "start_date": "2024-10-21",
        "due_date": "2024-10-25",
        "status": "New",
        "priority": "High",
        "created_at": "2024-10-20",
        "updated_at": "2024-10-20",
        "notes": [
            {
                "id": 1,
                "subject": "Note 1",
                "note": "Details of the first note",
                "attachments": null
            },
            {
                "id": 2,
                "subject": "Note 2",
                "note": "Details of the second note",
                "attachments": null
            }
        ]
    },
    {
        "id": 2,
        "subject": "Task 2",
        "description": "Description for Task 2",
        "start_date": "2024-10-22",
        "due_date": "2024-10-26",
        "status": "Incomplete",
        "priority": "Medium",
        "notes": []
    }
]
`

  * Error (401): If the user is not authenticated.


## 5.Add a Note to an Existing Task

* Endpoint: `/api/tasks/{task_id}/notes`

* Method: POST 

* Description: This endpoint is used to add a note to an existing task. You must provide the task_id in the URL and pass the note details in the request body. This endpoint requires authentication.

* Request Headers:
  * Authorization: Bearer your-api-token

* Request URL: 
  * Replace {task_id} with the actual ID of the task you are adding a note to:
    
    `/api/tasks/1/notes
`

* Request Body: 

  `{
    "subject": "Note Subject",
    "note": "Details of the note",
    "attachments": ["file1.jpg", "file2.pdf"]
}
`

* Response: 
  
  * Success (201): A confirmation message after successfully adding the note.

     `{
  "message": "Note added successfully"
}
`

  * Error (422): Validation errors if the input data does not meet the criteria.
  * Error (404): If the task with the given ID does not exist.


## 6. Logout User

* Endpoint: `api/logout`

* Method: POST

* Description : This endpoint allows the authenticated user to log out, revoking their current token.

* Request Headers: 
  * Authorization: Bearer your-api-token

* Response: 
  * Success (204): If the token is successfully revoked, the user is logged out.
  * Error (401): If the user is not authenticated.



