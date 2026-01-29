![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
##  5-copilot-on-github.yml Configuration File Documentation

**1. Overview:**

This YAML configuration file defines a GitHub Actions workflow named "Step 5" designed to automate the review and completion process for student exercises hosted on GitHub. It triggers on closed pull requests targeting the `main` branch. The workflow utilizes custom actions (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml` and `skills/exercise-toolkit/.github/workflows/finish-exercise.yml`) to interact with the repository, retrieve issue information, generate review content, and ultimately mark the exercise as complete.

This configuration file is likely part of an educational or training platform built using GitHub Actions, potentially for teaching coding concepts or showcasing specific technologies. It focuses on providing structured feedback and guidance to students as they progress through a series of exercises within a GitHub repository.

**2. File Name:** 5-copilot-on-github.yml

**3. Detailed Documentation:**

   - **on:**
     - Description: Specifies the events that trigger the workflow. In this case, it triggers on closed pull requests to the `main` branch.
     - Default Value: Not applicable (defined as "pull_request")
     - Possible Values: Various GitHub event types like `push`, `pull_request`, `issue_comment`, etc.

   - **permissions:**
     - Description: Defines the permissions required for the workflow to execute actions within the repository.
     - Default Value: Not applicable (defined as "contents", "actions", and "issues")
     - Possible Values: Various GitHub permissions like `read`, `write`, `delete`, etc.

   - **env:**
     - Description: Sets environment variables that can be accessed within the workflow.
     - Default Value: Not applicable (defined as "REVIEW_FILE")
     - Possible Values: Any valid variable name and value pair.

   - **jobs:**
     - Description: Defines a set of jobs that will be executed as part of the workflow.
     - Default Value: Not applicable (defined as "find_exercise", "post_review_content", and "finish_exercise")
     - Possible Values: Any valid job name.

      - **find_exercise:**
        - Description: The first job, responsible for finding an existing issue in the repository related to the current exercise step.
        - Default Value: Not applicable (defined as "name", "uses")
        - Possible Values: Various options for defining job execution conditions, names, actions to use, and dependencies.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Find Exercise Issue"

         - **uses:**
           - Description: Specifies the custom action to be used for this job.
           - Default Value: "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"

      - **post_review_content:**
        - Description: The second job, responsible for generating and posting a review comment on the issue based on student work.
        - Default Value: Not applicable (defined as "name", "needs", "runs-on", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps within the job.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Post review content"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` completes before this job runs.
           - Default Value: ["find_exercise"]

         - **runs-on:**
           - Description: Specifies the runner environment for this job.
           - Default Value: "ubuntu-latest"

         - **env:**
           - Description: Sets environment variables accessible within the job.
           - Default Value: Not applicable (defined as "ISSUE_REPOSITORY" and "ISSUE_NUMBER")

         - **steps:**
           - Description: Defines a sequence of actions to be executed within the job.
           - Default Value: Not applicable (defined as various steps like "Checkout", "Get response templates", "Create comment - step finished - final review next", "Create comment - add review content", and "Disable current workflow")

      - **finish_exercise:**
        - Description: The third job, responsible for marking the exercise as complete.
        - Default Value: Not applicable (defined as "name", "needs", "uses", and "with")
        - Possible Values: Various options for defining job execution conditions, names, dependencies, actions to use, and input parameters.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Finish Exercise"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` and `post_review_content` complete before this job runs.
           - Default Value: ["find_exercise", "post_review_content"]

         - **uses:**
           - Description: Specifies the custom action to be used for this job.
           - Default Value: "skills/exercise-toolkit/.github/workflows/finish-exercise.yml@v0.7.1"

         - **with:**
           - Description: Defines input parameters passed to the `finish_exercise` action.
           - Default Value: Not applicable (defined as "issue-url" and "exercise-title")



**4. Key Variables and Configurations:**

* **REVIEW_FILE:** Specifies the path to a Markdown file containing review content for the exercise. This file is likely located within the repository's `.github/steps` directory.
* **ISSUE_REPOSITORY:** Holds the GitHub repository name where the workflow is running.
* **ISSUE_NUMBER:** Stores the number of the issue used for tracking student progress in the exercise.

**5. Assumptions and Dependencies:**

* The workflow assumes that a custom action (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`) exists to locate an existing issue related to the current exercise step.
* It also relies on another custom action (`skills/exercise-toolkit/.github/workflows/finish-exercise.yml`) for marking the exercise as complete.
* The workflow depends on external tools like `GrantBirki/comment` for interacting with GitHub issues and updating their content.



**6. Edge Cases and Error Handling:**

The provided configuration file doesn't explicitly handle edge cases or errors. However, the use of custom actions likely includes its own error handling mechanisms. For example:
* If the `find_exercise-issue` action fails to locate an issue, it might return an appropriate error code or message.
* The `finish_exercise` action might have specific logic for handling cases where the exercise cannot be marked as complete (e.g., missing required information).

**7. Dependencies and Libraries:**

This configuration file relies on:

* **GitHub Actions:** The platform for executing workflows.
* **Custom Action:** `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: This action is crucial for retrieving issue information related to the current exercise step.
* **Custom Action:** `skills/exercise-toolkit/.github/workflows/finish-exercise.yml`: Used for marking the exercise as complete.
* **`GrantBirki/comment` Action:** Used for interacting with GitHub issues and updating their content.



**8. Pseudo Code:**

```
// Workflow Triggered on Closed Pull Requests to the "main" Branch

IF repository is NOT a template THEN
  START job "find_exercise"
    USE custom action "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"
    TO retrieve issue number and repository information

  END job

  START job "post_review_content"
    DEPENDS on job "find_exercise"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    FIND last comment in the retrieved issue
    UPDATE comment with review content based on student work
    DISABLE current workflow and ENABLE next workflow ("Step 6")

  END job



  START job "finish_exercise"
    DEPENDS on jobs "find_exercise", "post_review_content"
    USE custom action "skills/exercise-toolkit/.github/workflows/finish-exercise.yml@v0.7.1"
    PASS issue URL and exercise title as input parameters

  END job



```




