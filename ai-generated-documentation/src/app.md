![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## app.py Documentation

**1. Overview:**

This Python code implements a simple REST API using FastAPI for managing extracurricular activities at Mergington High School. It allows students to view available activities and sign up for them. The data is currently stored in memory, but it could be easily extended to use a database for persistence.

**2. Package/module name:** None explicitly defined. This is a standalone Python script.

**3. Class/file name:** app.py

**4. Detailed Documentation:**

* **`app = FastAPI(...)`**:
    - Initializes a FastAPI application instance named `app`. 
    - Sets the title and description of the API using the provided arguments.

* **`app.mount("/static", StaticFiles(...))`**:
    - Mounts the static files directory at the URL path "/static". This allows serving HTML, CSS, and JavaScript files from the "static" folder within the project.

* **`activities = {...}`**:
    - Defines an in-memory dictionary named `activities` to store activity data. Each key is an activity name (string), and the value is another dictionary containing details like description, schedule, maximum participants, and a list of current participants (email addresses).

* **`@app.get("/")`**:
    - Decorator defining a GET endpoint at the root path ("/"). 
    - The `root()` function redirects all requests to "/static/index.html", likely assuming an HTML file in the "static" directory serves as the main user interface.

* **`@app.get("/activities")`**:
    - Decorator defining a GET endpoint at the path "/activities". 
    - The `get_activities()` function returns the entire `activities` dictionary, providing all activity data to clients making this request.

* **`@app.post("/activities/{activity_name}/signup")`**:
    - Decorator defining a POST endpoint at the path "/activities/{activity_name}/signup". 
    - The `signup_for_activity()` function handles student signups. It takes two parameters: `activity_name` (string) and `email` (string).

    - **Parameters:**
        - `activity_name`: Name of the activity to sign up for.
        - `email`: Email address of the student signing up.

    - **Return Values:**
        - A dictionary containing a success message indicating the signup was successful.

    - **Important Logic:**
        - **Validation:** Checks if the provided `activity_name` exists in the `activities` dictionary. If not, it raises an HTTPException with a 404 (Not Found) status code and an appropriate error message.
        - **Signup:** Retrieves the specific activity from the `activities` dictionary based on the `activity_name`. Appends the provided `email` to the "participants" list of that activity.

**5. Dependencies and Libraries:**

* **FastAPI:** A modern, high-performance web framework for building APIs with Python.
* **HTTPException:** Used for raising HTTP exceptions with specific status codes and messages.
* **StaticFiles:** Middleware for serving static files from a specified directory.
* **Pathlib:** Provides an object-oriented way to interact with files and directories.

**6. Pseudo Code:**


```
// Main Program Logic (app.py)

1. Initialize FastAPI application instance named "app".
2. Set the API title and description using provided arguments.
3. Mount static files directory at "/static" path for serving HTML, CSS, and JavaScript.
4. Define an in-memory dictionary "activities" to store activity data.
5. Create a GET endpoint at root path ("/") that redirects requests to "/static/index.html".
6. Create a GET endpoint at "/activities" that returns the entire "activities" dictionary.
7. Create a POST endpoint at "/activities/{activity_name}/signup" that handles student signups:
    - Receive activity name and email address as parameters.
    - Validate if the activity exists in the "activities" dictionary.
      - If not found, raise an HTTPException with 404 status code and error message.
    - Retrieve the specific activity from the dictionary.
    - Add the provided email address to the "participants" list of that activity.
    - Return a success message indicating signup completion.



```

**7. Edge Cases and Error Handling:**

* **Activity Not Found:** The `signup_for_activity()` function checks if the requested activity exists in the `activities` dictionary. If not, it raises an HTTPException with a 404 status code, informing the client that the activity was not found.
* **Potential Data Validation:** While the code doesn't explicitly validate email addresses, you could add validation logic to ensure they are in a valid format.



