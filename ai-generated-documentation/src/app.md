![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## app.py Documentation

**1. Overview:**

This Python code implements a simple REST API using FastAPI for managing extracurricular activities at Mergington High School. It allows students to view available activities and sign up for them. The API uses an in-memory database (`activities`) to store activity information and participant lists. 

**2. Package/module name:** None explicitly defined. This is a standalone Python script.

**3. Class/file name:** app.py

**4. Detailed Documentation:**


   - **`app = FastAPI(...)`**: Initializes a FastAPI application instance with the title and description specified.
   - **`app.mount("/static", StaticFiles(...))`**: Mounts the static files directory (likely containing HTML, CSS, and JavaScript) at the "/static" URL path. This allows serving static content to the web browser.

   - **`activities = {...}`**: Defines an in-memory dictionary representing the activity database. Each key is an activity name, and the value is a nested dictionary containing details like description, schedule, maximum participants, and a list of current participants.

   - **`@app.get("/")`**: Decorator defining the root route (`/`). When accessed, it redirects to the "index.html" file located in the "/static" directory.
   - **`@app.get("/activities")`**: Decorator defining a GET route for `/activities`. Returns the entire `activities` dictionary as JSON.

   - **`@app.post("/activities/{activity_name}/signup")`**: Decorator defining a POST route for signing up for an activity.
     - **Parameters:**
       - `activity_name`: The name of the activity to sign up for (path parameter).
       - `email`: The email address of the student signing up (query parameter).
     - **Return Values**: A JSON response indicating success and including a message confirming the signup.

     - **Important Logic:**
       - Validates if the specified activity exists in the `activities` dictionary. If not, raises an HTTPException with a 404 Not Found status code.
       - Retrieves the specific activity details from the dictionary.
       - Appends the provided email to the "participants" list of the activity.

**5. Pseudo Code:**



```
// Main Program Logic

1. Initialize FastAPI application instance
2. Mount static files directory at "/static" URL path
3. Define in-memory activity database ("activities")

4. **Route: "/" (GET)**
   - Redirect to "index.html" file located in "/static" directory

5. **Route: "/activities" (GET)**
   - Return the entire "activities" dictionary as JSON response

6. **Route: "/activities/{activity_name}/signup" (POST)**
   - Receive activity name and student email from request parameters
   - Check if the specified activity exists in the "activities" database
     - If not found, raise HTTPException with 404 status code
   - Retrieve the specific activity details
   - Add the student's email to the "participants" list of the activity
   - Return a JSON response confirming successful signup

```



**6. Dependencies and Libraries:**


* **FastAPI**: A modern, high-performance web framework for building APIs with Python. 
* **HTTPException**: Used for raising HTTP exceptions with specific status codes and messages.
* **StaticFiles**:  A FastAPI component for serving static files (HTML, CSS, JavaScript) from a specified directory.

**7. Edge Cases and Error Handling:**


* The code handles the case of an invalid activity name by raising an `HTTPException` with a 404 Not Found status code.
* No other explicit error handling is present in the provided code snippet.



