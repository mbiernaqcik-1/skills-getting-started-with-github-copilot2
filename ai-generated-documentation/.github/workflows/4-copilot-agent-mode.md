![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
##  4-copilot-agent-mode.yml Configuration File Documentation

**1. Overview:**

This YAML configuration file defines a GitHub Actions workflow named "Step 4". It's designed to automate the evaluation of student progress in a coding exercise hosted on GitHub. The workflow triggers on pushes to branches containing "accelerate-with-copilot" and changes within the `src/static/**` directory.  It utilizes custom actions (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml` and `skills/action-keyphrase-checker@v1`) to interact with the repository and assess student work.

This configuration file is likely part of an educational or training platform built using GitHub Actions, potentially for teaching coding concepts or showcasing specific technologies. It focuses on evaluating practical exercises within a structured learning environment. The workflow checks if students have integrated Copilot into their code by looking for specific keyphrases in `requirements.txt` and checking for the existence of a "tests" directory.

**2. File Name:** 4-copilot-agent-mode.yml

**3. Detailed Documentation:**

   - **on:**
     - Description: Specifies the events that trigger the workflow. In this case, it triggers on pushes to branches containing "accelerate-with-copilot" and changes within the `src/static/**` directory.
     - Default Value: Not applicable (defined as "push")
     - Possible Values: Various GitHub event types like `push`, `pull_request`, `issue_comment`, etc.

   - **permissions:**
     - Description: Defines the permissions required for the workflow to execute actions within the repository.
     - Default Value: Not applicable (defined as "contents", "actions", and "issues")
     - Possible Values: Various GitHub permissions like `read`, `write`, `delete`, etc.

   - **env:**
     - Description: Sets environment variables that can be accessed within the workflow.
     - Default Value: Not applicable (defined as "STEP_5_FILE")
     - Possible Values: Any valid variable name and value pair.

   - **jobs:**
     - Description: Defines a set of jobs that will be executed as part of the workflow.
     - Default Value: Not applicable (defined as "find_exercise" and "check_step_work")
     - Possible Values: Any valid job name.

      - **find_exercise:**
        - Description: The first job, responsible for finding an existing issue in the repository related to the current exercise step.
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
        - Description: The second job, responsible for checking student work based on the exercise instructions and providing feedback in the issue.
        - Default Value: Not applicable (defined as "name", "runs-on", "needs", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps within the job.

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

         - **steps:**
           - Description: Defines a sequence of actions to be executed within the job.
           - Default Value: Not applicable (defined as various steps like "Checkout", "Get response templates", "Find last comment", etc.)



      - **post_next_step_content:**
        - Description: The third job, responsible for updating the issue with information about the next step in the exercise.
        - Default Value: Not applicable (defined as "name", "needs", "runs-on", "env", and "steps")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, environment variables, and steps within the job.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Post next step content"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `find_exercise` and `check_step_work` complete before this job runs.
           - Default Value: ["find_exercise", "check_step_work"]

         - **runs-on:**
           - Description: Specifies the runner environment for this job.
           - Default Value: "ubuntu-latest"

         - **env:**
           - Description: Sets environment variables accessible within the job.
           - Default Value: Not applicable (defined as "ISSUE_REPOSITORY" and "ISSUE_NUMBER")



**4. Key Variables and Configurations:**

* **STEP_5_FILE:** Defines the path to the Markdown file containing content for the next step in the exercise. This file is likely located within the repository's `.github/steps` directory.
* **ISSUE_REPOSITORY:** Holds the GitHub repository name where the workflow is running.
* **ISSUE_NUMBER:** Stores the number of the issue used for tracking student progress in the exercise.

**5. Assumptions and Dependencies:**

* The workflow assumes that a custom action (`skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`) exists to locate an existing issue related to the current exercise step.
* It also relies on another custom action (`skills/action-keyphrase-checker@v1`) for checking specific keywords within branch names.
* The workflow depends on external tools like `peter-evans/find-comment` and `GrantBirki/comment` for interacting with GitHub issues and updating their content.

**6. Edge Cases and Error Handling:**

The provided configuration file doesn't explicitly handle edge cases or errors. However, the use of custom actions likely includes its own error handling mechanisms. For example:
* If the `find_exercise-issue` action fails to locate an issue, it might return an appropriate error code or message.
* The `check_step_work` job uses a conditional statement (`if`) to fail the workflow if the branch name check fails.

**7. Dependencies and Libraries:**

This configuration file relies on:

* **GitHub Actions:** The platform for executing workflows.
* **Custom Action:** `skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml`: This action is crucial for retrieving issue information related to the current exercise step.
* **Custom Action:** `skills/action-keyphrase-checker@v1`: Used for checking specific keywords within branch names.
* **`peter-evans/find-comment` Action:** Used for finding comments within GitHub issues.
* **`GrantBirki/comment` Action:** Used for interacting with GitHub issues and updating their content.



**8. Pseudo Code:**

```
// Workflow Triggered on Push to Branches Containing "accelerate-with-copilot" AND Changes in src/static/**

IF repository is NOT a template THEN
  START job "find_exercise"
    USE custom action "skills/exercise-toolkit/.github/workflows/find-exercise-issue.yml@v0.7.0"
    TO retrieve issue number and repository information

  END job

  START job "check_step_work"
    DEPENDS on job "find_exercise"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    FIND last comment in the retrieved issue
    UPDATE comment with feedback based on student work in src/static/**
    CHECK if branch name contains specific keyphrase ("accelerate-with-copilot")
    IF keyphrase is NOT found THEN
      FAIL job execution
    ENDIF
    UPDATE comment with results of the check
    CHECK for pytest keyphrase in requirements.txt file
    IF pytest keyphrase is NOT found THEN
      ADD error message to comment
    ENDIF
    CHECK if tests directory exists
    IF tests directory is NOT found THEN
      ADD error message to comment
    ENDIF
    UPDATE comment with results of the checks

  END job



  START job "post_next_step_content"
    DEPENDS on jobs "find_exercise", "check_step_work"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    CREATE comment in issue with information about the next step
    CREATE comment in issue with content for the next step
    CREATE comment in issue encouraging student progress
    DISABLE current workflow and ENABLE next workflow ("Step 5")

  END job



```




