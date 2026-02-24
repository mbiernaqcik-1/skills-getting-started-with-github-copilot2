![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
##  0-start-exercise.yml Configuration File Documentation

**1. Overview:**

This YAML configuration file defines a GitHub Actions workflow named "Step 0 - Start Exercise". It's designed to automate the initial steps of a coding exercise hosted on GitHub. The workflow triggers on pushes to the `main` branch and utilizes a custom action (`skills/exercise-toolkit/.github/workflows/start-exercise.yml`) to initiate the exercise process.

This configuration file is likely part of an educational or training platform built using GitHub Actions, potentially for teaching coding concepts or showcasing specific technologies. 

**2. File Name:**

0-start-exercise.yml

**3. Detailed Documentation:**

   - **on:**
     - Description: Specifies the events that trigger the workflow. In this case, it triggers on pushes to the `main` branch.
     - Default Value: Not applicable (defined as "push" and "branches")
     - Possible Values: Various GitHub event types like `push`, `pull_request`, `issue_comment`, etc.

   - **permissions:**
     - Description: Defines the permissions required for the workflow to execute actions within the repository.
     - Default Value: Not applicable (defined as "contents", "actions", and "issues")
     - Possible Values: Various GitHub permissions like `read`, `write`, `delete`, etc.

   - **env:**
     - Description: Sets environment variables that can be accessed within the workflow.
     - Default Value: Not applicable (defined as "STEP_1_FILE")
     - Possible Values: Any valid variable name and value pair.

   - **jobs:**
     - Description: Defines a set of jobs that will be executed as part of the workflow.
     - Default Value: Not applicable (defined as "start_exercise" and "post_next_step_content")
     - Possible Values: Any valid job name.

      - **start_exercise:**
        - Description: The first job in the workflow, responsible for initiating the exercise process using a custom action.
        - Default Value: Not applicable (defined as "if", "name", "uses", and "with")
        - Possible Values: Various options for defining job execution conditions, names, actions to use, and parameters to pass.

         - **if:**
           - Description: Defines a condition that must be met for the job to run. In this case, it ensures the workflow doesn't run on template repositories.
           - Default Value: Not applicable (defined as "!github.event.repository.is_template")
           - Possible Values: Any valid expression evaluating to true or false.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Start Exercise"

         - **uses:**
           - Description: Specifies the custom action to be used for this job.
           - Default Value: "skills/exercise-toolkit/.github/workflows/start-exercise.yml@v0.7.3"

         - **with:**
           - Description: Passes parameters to the custom action.
           - Default Value: Not applicable (defined as "exercise-title" and "intro-message")
           - Possible Values: Any valid parameter name and value pair accepted by the custom action.

      - **post_next_step_content:**
        - Description: The second job, responsible for posting content related to the next step of the exercise in an issue.
        - Default Value: Not applicable (defined as "name", "runs-on", "needs", and "env")
        - Possible Values: Various options for defining job execution conditions, names, runners, dependencies, and environment variables.

         - **name:**
           - Description: Sets the name of the job, displayed in the GitHub Actions interface.
           - Default Value: "Post next step content"

         - **runs-on:**
           - Description: Specifies the runner environment for this job.
           - Default Value: "ubuntu-latest"

         - **needs:**
           - Description: Defines dependencies between jobs, ensuring that `start_exercise` completes before this job runs.
           - Default Value: ["start_exercise"]

         - **env:**
           - Description: Sets environment variables accessible within the job.
           - Default Value: Not applicable (defined as "ISSUE_NUMBER" and "ISSUE_REPOSITORY")
           - Possible Values: Any valid variable name and value pair.



**4. Pseudo Code:**


```
// Workflow Triggered on Push to Main Branch

IF repository is NOT a template THEN
  START job "start_exercise"
    USE custom action "skills/exercise-toolkit/.github/workflows/start-exercise.yml@v0.7.3"
    WITH parameters:
      exercise-title: "Getting Started with GitHub Copilot"
      intro-message: "Welcome to the exciting world of GitHub Copilot! 🚀 In this exercise, you'll unlock the potential of this AI-powered coding assistant to accelerate your development process. Let's dive in and have some fun exploring the future of coding together! 💻✨"

  END job
ELSE
  // Do nothing - workflow skips for template repositories

ENDIF

START job "post_next_step_content"
  DEPENDS on job "start_exercise"
    CHECKOUT repository code
    GET response templates from "skills/exercise-toolkit" repository
    CREATE comment in issue using content from "${ env.STEP_1_FILE }"
    CREATE comment in issue with watching for progress message
    ENABLE next step workflow ("Step 1")

END job



```


**5. Edge Cases and Error Handling:**

The provided configuration file doesn't explicitly handle edge cases or errors. However, the use of a custom action (`skills/exercise-toolkit/.github/workflows/start-exercise.yml`) likely includes its own error handling mechanisms. 

**6. Dependencies and Libraries:**

This configuration relies on:

* **GitHub Actions:** The platform for executing workflows.
* **Custom Action:** `skills/exercise-toolkit/.github/workflows/start-exercise.yml`: This action is crucial for initiating the exercise process. Its functionality and dependencies are not explicitly defined in this file.
* **`GrantBirki/comment` Action:** Used to create comments within issues.

**Equivalent Configurations:**

While this configuration is specific to GitHub Actions, similar workflows can be implemented using other platforms like GitLab CI or Jenkins. The core logic of triggering a workflow on code changes and executing custom actions remains consistent across these platforms.



