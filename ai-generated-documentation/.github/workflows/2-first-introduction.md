![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
##  2-first-introduction.yml Configuration File Documentation

**1. Overview:**

This YAML configuration file defines a GitHub Actions workflow named "Step 2". It's designed to automate the process of evaluating student progress in a coding exercise hosted on GitHub. The workflow triggers on pushes to branches containing "accelerate-with-copilot" and modifications to the `src/app.py` file. It utilizes custom actions (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`, `skills/action-keyphrase-checker@v1`, and `GrantBirki/comment@v2.1.1`) to locate an issue related to the exercise, check student work against specific criteria (branch name), provide feedback within the issue, and prepare for the next step in the learning process.

This configuration file is likely part of an educational or training platform built using GitHub Actions, potentially for teaching coding concepts or showcasing specific technologies. 

**2. File Name:**

2-first-introduction.yml

**3. Detailed Documentation:**


   - **on:**
     - Description: Specifies the events that trigger the workflow. In this case, it triggers on pushes to branches containing "accelerate-with-copilot" and changes to `src/app.py`.
     - Default Value: Not applicable (defined as "push")
     - Possible Values: Various GitHub event types like `push`, `pull_request`, `issue_comment`, etc.

   - **permissions:**
     - Description: Defines the permissions required for the workflow to execute actions within the repository.
     - Default Value: Not applicable (defined as "contents", "actions", and "issues")
     - Possible Values: Various GitHub permissions like `read`, `write`, `delete`, etc.

   - **env:**
     - Description: Sets environment variables that can be accessed within the workflow.
     - Default Value: Not applicable (defined as "STEP_3_FILE")
     - Possible Values: Any valid variable name and value pair.

   - **jobs:**
     - Description: Defines a set of jobs that will be executed as part of the workflow.
     - Default Value: Not applicable (defined as "find_exercise", "check_step_work", and "post_next_step_content")
     - Possible Values: Any valid job name.

      - **find_exercise:**
        - Description: The first job, responsible for finding an issue related to the current exercise using a custom action.
        - Default Value: Not applicable (defined as "name", "uses", and "needs")
        - Possible Values: Various options for defining job execution conditions, names, actions to use, and dependencies.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Find Exercise Issue"

         - **uses:**
           - Description: Specifies the custom action to be used for this job.
           - Default Value: "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` completes before the next job runs.
           - Default Value: None (no explicit dependencies)

      - **check_step_work:**
        - Description: The second job, responsible for checking student work against specific criteria and updating the issue with feedback.
        - Default Value: Not applicable (defined as "name", "runs-on", "needs", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Check step work"

         - **runs-on:**
           - Description: Specifies the runner environment for this job.
           - Default Value: "ubuntu-latest"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` completes before this job runs.
           - Default Value: ["find_exercise"]

         - **env:**
           - Description: Sets environment variables accessible within the job.
           - Default Value: Not applicable (defined as "ISSUE_REPOSITORY" and "ISSUE_NUMBER")
           - Possible Values: Any valid variable name and value pair.

         - **steps:**
           - Description: Defines a sequence of steps to be executed within the job.
           - Default Value: Not applicable (defined as various step names, actions, with parameters, etc.)



      - **post_next_step_content:**
        - Description: The third job, responsible for posting content related to the next step of the exercise in an issue.
        - Default Value: Not applicable (defined as "name", "runs-on", "needs", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Post next step content"

         - **runs-on:**
           - Description: Specifies the runner environment for this job.
           - Default Value: "ubuntu-latest"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` and `check_step_work` complete before this job runs.
           - Default Value: ["find_exercise", "check_step_work"]

         - **env:**
           - Description: Sets environment variables accessible within the job.
           - Default Value: Not applicable (defined as "ISSUE_REPOSITORY" and "ISSUE_NUMBER")
           - Possible Values: Any valid variable name and value pair.

         - **steps:**
           - Description: Defines a sequence of steps to be executed within the job.
           - Default Value: Not applicable (defined as various step names, actions, with parameters, etc.)



   - **STEP_3_FILE:**
     - Description: The path to the Markdown file containing content for the next step of the exercise.
     - Default Value: ".github/steps/3-copilot-edits.md"

**4. Key Variables and Configurations:**


* **STEP_3_FILE:** This environment variable defines the location of the Markdown file containing content for the next step of the exercise.



**5. Assumptions and Dependencies:**


* **GitHub Actions:** The workflow relies heavily on GitHub Actions for its execution and functionality.
* **Custom Actions:**  The workflow utilizes three custom actions: 
    * `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: Responsible for locating the exercise issue within the repository.
    * `skills/action-keyphrase-checker@v1`: Used to check if a specific keyphrase (branch name) is present in the current branch.
    * `GrantBirki/comment@v2.1.1`: Used to update comments within the issue.

* **Markdown Files:** The workflow assumes the existence of Markdown files (`exercise-toolkit/markdown-templates/*`) for generating comments and feedback within the issue.



**6. Equivalent Configurations:**


While this configuration is specific to GitHub Actions, similar workflows can be implemented using other platforms like GitLab CI or Jenkins. The core logic of triggering a workflow on code changes and executing custom actions remains consistent across these platforms.

**7. Edge Cases and Error Handling:**


* **Issue Not Found:** If the `find_exercise` action fails to locate an issue, the workflow might halt or produce an error message.
* **Branch Name Check Failure:** The `check-branch` step uses a custom action (`skills/action-keyphrase-checker@v1`) to verify if the branch name contains the expected keyphrase ("accelerate-with-copilot"). If this check fails, the workflow will exit with an error code (exit 1).
* **Action Failures:** The workflow includes basic error handling by using `continue-on-error` for some steps. However, more robust error handling could be implemented to log errors, retry actions, or provide more informative feedback.



**8. Dependencies and Libraries:**

* **GitHub Actions:** This configuration relies heavily on GitHub Actions for its execution and functionality.
* **Custom Actions:** The workflow utilizes three custom actions: 
    * `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: Responsible for locating the exercise issue within the repository.
    * `skills/action-keyphrase-checker@v1`: Used to check if a specific keyphrase (branch name) is present in the current branch.
    * `GrantBirki/comment@v2.1.1`: Used to update comments within the issue.

**9. Pseudo Code:**



```
// Workflow Triggered on Push to Branches Containing "accelerate-with-copilot" and Changes to src/app.py

IF branch name contains "accelerate-with-copilot" AND changes detected in src/app.py THEN
  START job "find_exercise"
    USE custom action "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"
    TO FIND exercise issue in repository

  START job "check_step_work"
    DEPENDS on job "find_exercise"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    FIND last comment in the exercise issue
    UPDATE last comment with feedback based on student work (branch name check)
    IF branch name does NOT contain "accelerate-with-copilot" THEN
      EXIT job with error code 1

  START job "post_next_step_content"
    DEPENDS on jobs "find_exercise", "check_step_work"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    CREATE comment in issue using content from "${ env.STEP_3_FILE }"
    CREATE comment with watching for progress message
    DISABLE current workflow ("Step 2")
    ENABLE next workflow ("Step 3")

ENDIF



```




