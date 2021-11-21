In this page you'll find a step-by-step guide on how to set up Dynacover to run with GitHub actions. Before getting started, make sure you have the following information available:

- `DYNA_TWITTER_KEY`: your Twitter application consumer key or App Key.
- `DYNA_TWITTER_SECRET`: your Twitter application consumer secret or App Secret.
- `DYNA_TWITTER_TOKEN`: your personal user token.
- `DYNA_TWITTER_TOKEN_SECRET`: your personal user token secret.
- `DYNA_GITHUB_TOKEN` (optional): your GitHub personal token (for pulling GitHub Sponsors).

For more information, check [this tutorial](https://dev.to/erikaheidi/how-to-dynamically-update-twitter-cover-image-to-show-latest-followers-using-php-gd-and-twitteroauth-62n).

### Step 1: Create an empty GitHub repository

![Creating a new repository on GitHub](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/create_repo.gif)


### Step 2: Set up required repository secrets

![Accessing repository secrets](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/access_secrets.gif)

- `DYNA_TWITTER_KEY`: your Twitter application consumer key or App Key.
- `DYNA_TWITTER_SECRET`: your Twitter application consumer secret or App Secret.
- `DYNA_TWITTER_TOKEN`: your personal user token.
- `DYNA_TWITTER_TOKEN_SECRET`: your personal user token secret.
- `DYNA_GITHUB_TOKEN` (optional): your GitHub personal token (for pulling GitHub Sponsors).

![Add repository secret](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/add_secret.gif)

## Step 3: Set up a Dynacover workflow
![Create a new workflow](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/create_a_workflow.gif)

The following example will set up a workflow to run once every hour. 

```yml
name: Update Twitter Header Image with Dynacover
on:
  schedule:
    - cron: "0 * * * *"
  workflow_dispatch:
jobs:
  main:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          path: 'dynacover_custom'
      - name: 'Update Dynacover image and upload to Twitter'
        uses: erikaheidi/dynacover-actions@v4.2
        env:
          # Uncomment and change accordingly to customize your cover
          #DYNA_DEFAULT_TEMPLATE: dynacover.json
          #DYNA_TEMPLATES_DIR: ${{ github.workspace }}/dynacover_custom
          #DYNA_IMAGES_DIR: ${{ github.workspace }}/dynacover_custom
          DYNA_TWITTER_KEY: ${{ secrets.TW_CONSUMER_KEY }}
          DYNA_TWITTER_SECRET: ${{ secrets.TW_CONSUMER_SECRET }}
          DYNA_TWITTER_TOKEN: ${{ secrets.TW_USER_TOKEN }}
          DYNA_TWITTER_TOKEN_SECRET: ${{ secrets.TW_USER_TOKEN_SECRET }}
          DYNA_GITHUB_TOKEN: ${{ secrets.DYNA_GITHUB_TOKEN }}
```

![Commit Dynacover workflow to your repository](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/commit_workflow.gif)

### Step 4: Test the Workflow

Access the `Actions` tab of the repository where you've set up this workflow, select the Dynacover workflow on the left menu, and then click on the `Run workflow` button on the right.

![Run action manually](https://erikaheidi.ams3.digitaloceanspaces.com/dynacover/run_action.png)

Once the the action has finished running, check your Twitter profile to see if the header image was updated successfully.