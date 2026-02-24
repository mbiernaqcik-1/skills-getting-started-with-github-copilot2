![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
##  5-copilot-on-github.yml Configuration File Documentation

**1. Overview:**

This YAML configuration file defines a GitHub Actions workflow named "Step 5". It's designed to automate the process of reviewing student progress in a coding exercise hosted on GitHub after they have completed it. The workflow triggers on closed pull requests merged into the `main` branch and utilizes custom actions (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`, `GrantBirki/comment@v2.1.1`) to automate various tasks within the workflow.

This configuration file is likely part of an educational or training platform built using GitHub Actions, potentially for teaching coding concepts or showcasing specific technologies. It leverages custom actions to locate the relevant exercise issue, generate review content based on student work, and update the issue with feedback and instructions for the next step in the learning process.

**2. File Name:** 5-copilot-on-github.yml

**3. Detailed Documentation:**


   - **on:**
     - Description: Specifies the events that trigger the workflow. In this case, it triggers on closed pull requests merged into the `main` branch.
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

      - **post_review_content:**
        - Description: The second job, responsible for posting review content and updating the issue with feedback based on student work.
        - Default Value: Not applicable (defined as "name", "runs-on", "needs", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Post review content"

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



      - **finish_exercise:**
        - Description: The third job, responsible for finalizing the exercise and potentially moving the student to the next stage in the learning process.
        - Default Value: Not applicable (defined as "name", "needs", "uses", and "with")
        - Possible Values: Various options for defining job execution conditions, names, dependencies, actions to use, and parameters.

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
           - Description: Defines parameters passed to the custom action.
           - Default Value: Not applicable (defined as "issue-url", and "exercise-title")



   - **REVIEW_FILE:**
     - Description: The path to the Markdown file containing content for the review section of the exercise.
     - Default Value: ".github/steps/x-review.md"

**4. Key Variables and Configurations:**


* **REVIEW_FILE:** This environment variable defines the location of the Markdown file containing content for the review section of the exercise.



**5. Assumptions and Dependencies:**


* **GitHub Actions:** The workflow relies heavily on GitHub Actions for its execution and functionality.
* **Custom Actions:**  The workflow utilizes two custom actions: 
    * `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: Responsible for locating the exercise issue within the repository.
    * `GrantBirki/comment@v2.1.1`: Used to update comments within the issue.

* **Markdown Files:** The workflow assumes the existence of Markdown files (`exercise-toolkit/markdown-templates/*`) for generating comments and feedback within the issue.



**6. Equivalent Configurations:**


While this configuration is specific to GitHub Actions, similar workflows can be implemented using other platforms like GitLab CI or Jenkins. The core logic of triggering a workflow on code changes and executing custom actions remains consistent across these platforms.

**7. Edge Cases and Error Handling:**


* **Issue Not Found:** If the `find_exercise` action fails to locate an issue, the workflow might halt or produce an error message.
* **Action Failures:** The workflow includes basic error handling by using `continue-on-error` for some steps. However, more robust error handling could be implemented to log errors, retry actions, or provide more informative feedback.



**8. Dependencies and Libraries:**

* **GitHub Actions:** This configuration relies heavily on GitHub Actions for its execution and functionality.
* **Custom Actions:** The workflow utilizes two custom actions: 
    * `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: Responsible for locating the exercise issue within the repository.
    * `GrantBirki/comment@v2.1.1`: Used to update comments within the issue.



**9. Pseudo Code:**



```
// Workflow Triggered on Closed Pull Requests Merged into "main" Branch

IF pull request is closed and merged into "main" THEN
  START job "find_exercise"
    USE custom action "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"
    TO FIND exercise issue in repository

  START job "post_review_content"
    DEPENDS on job "find_exercise"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    FIND last comment in the exercise issue
    UPDATE last comment with review content based on student work (branch name check)
    DISABLE current workflow ("Step 5")

  START job "finish_exercise"
    DEPENDS on jobs "find_exercise", "post_review_content"
    USE custom action "skills/exercise-toolkit/.github/workflows/finish-exercise.yml@v0.7.1"
    TO finalize the exercise and potentially move student to next stage

ENDIF



```




