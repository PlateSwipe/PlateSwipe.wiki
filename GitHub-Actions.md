## GitHub Actions Wiki

### What is GitHub Actions?
GitHub Actions is a powerful CI/CD (Continuous Integration and Continuous Deployment) tool provided by GitHub. It allows developers to automate workflows, such as building, testing, and deploying applications directly within their GitHub repositories. GitHub Actions uses YAML configuration files to define workflows, where each workflow consists of one or more jobs that execute defined steps.

#### Key Components of GitHub Actions
1. **Workflow**: A process defined in a `.yml` file within the `.github/workflows` directory. Workflows can be triggered by specific events, such as a `push` or `pull_request`.
2. **Job**: Each workflow can have multiple jobs, which are independent units of work. Jobs run on GitHub-hosted or self-hosted runners.
3. **Step**: Steps are individual tasks within a job, often commands or scripts that accomplish specific goals, like running tests or deploying code.
4. **Runner**: A server that runs the jobs specified in workflows. GitHub provides hosted runners, or you can use your own (self-hosted) runners.

### Creating a GitHub Action Workflow
To create a GitHub Action, follow these steps:

1. **Create a Workflow File**:
   - Navigate to the `.github/workflows` directory in your repository.
   - Create a new YAML file (e.g., `ci.yml`) to define the workflow. Each file represents a distinct workflow that can be triggered by specific events.

2. **Define Triggers**:
   - In the workflow file, specify the event that triggers the workflow, such as:
     ```yaml
     on:
       push:
         branches:
           - main
           - 'feature/**'
       pull_request:
         types:
           - opened
           - synchronize
     ```
   - This configuration triggers the workflow on pushes to specific branches or on pull requests.

3. **Define Jobs and Steps**:
   - Add jobs to the workflow, each with specific steps. For example, a job might include steps to set up a JDK, build an application, run tests, or deploy code.
     ```yaml
     jobs:
       build:
         runs-on: ubuntu-latest
         steps:
           - name: Checkout
             uses: actions/checkout@v3
           - name: Set up JDK
             uses: actions/setup-java@v3
             with:
               java-version: '11'
           - name: Build
             run: ./gradlew build
     ```

4. **Run and Monitor the Workflow**:
   - Push the workflow file to the repository. The defined workflow runs automatically based on the specified triggers. Monitor the workflow status in the **Actions** tab on GitHub.

### Benefits of GitHub Actions
- **Automation**: Automates repetitive tasks, improving development efficiency.
- **Flexibility**: Customizable workflows with multiple jobs and complex dependencies.
- **Integration**: Seamless integration with GitHub, providing access to repository events, metadata, and secrets.
- **Community and Reusable Actions**: Extensive marketplace of reusable actions created by the community.

### Purpose and Description of Each Workflow

#### CI - Test Runner with Sonar
- **Trigger**: Runs on push to `main`, `feature/**`, `chore/**`, and `fix/**` branches, and on `pull_request` events.
- **Purpose**: 
  - This workflow performs CI checks to ensure the integrity of the application on every code change.
  - It checks out the repository, sets up the JDK, and builds the application in debug mode.
  - It caches Gradle and AVD files to speed up subsequent builds.
  - It runs unit and instrumentation tests using an Android emulator configured with CameraX support for testing camera features.
  - Finally, it generates a code coverage report and uploads it to SonarCloud for analysis.

- **Link**: [CI - Test Runner with Sonar](https://github.com/PlateSwipe/PlateSwipe/actions/workflows/ci.yml)

#### APK-Debug Build
- **Trigger**: Runs only on push events to branches starting with `release/**`.
- **Purpose**:
  - This workflow focuses on building a debug APK when preparing for a release.
  - It checks out the repository, sets up JDK 11, builds the APK in debug mode, and uploads the APK as an artifact. 
  - This allows easy access to the APK for testing and further QA analysis before final deployment.

- **Link**: [APK-Debug Build](https://github.com/PlateSwipe/PlateSwipe/actions/workflows/build.yml)

These workflows automate the CI process, ensuring all commits meet quality standards, and streamline the APK creation process for debugging and QA purposes.