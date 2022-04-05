1. Create a github access token
2. Set the GITHUB_TOKEN environment variable in your shell config (e.g. ~/.zshrc):
    ```
    export GITHUB_TOKEN=<your github access token>
    ```
3. Run this on the command line:
    ```
    git remote set-head origin main
    ```
4. Add this entry shell config (e.g. ~/.zshrc):
    ```
    function mkpr {
      BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD);
      hub pull-request -m "${BRANCH_NAME}"
    }

    ```