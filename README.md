# Preprint Recommender Runner

This repository is linked to [`preprint-recommender`](https://github.com/adigioacchino/preprint-recommender) and is used to run the preprint recommender system using GitHub Actions.

To set up the GitHub Actions workflow, follow the steps below.

## Repository setup

1. Create a duplicate of this repository using the "Use this template" button (more info in the official [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)).
2. Go to the "Settings" tab of your new repository.
3. Select "Secrets and variables" > "Actions".
4. Click on "New repository secret".
5. Add a new secret with the name `GENAI_API_KEY` and set its value to your Google GenAI API key.

## Seed papers setup

1. Create a folder named `seed_papers` in the root of your forked repository.
2. Add JSON files representing your seed papers in this folder. Each JSON file should have the following structure:

```json
{
  "title": "Title of the seed paper",
  "abstract": "Abstract of the seed paper"
}
```

Do not forget to push the folder with your seed papers to your repository, as the GitHub Actions workflow will need to access them.

We recommend starting with 5 to 10 seed papers that are closely related to your research interests.
Adding too few seed papers may result in less relevant recommendations, while adding too many results in higher number of suggestions, which reduces the interest of the daily recommendations.

## Configuration setup

As a last step, we need to configure `preprint-recommender` to decide which preprint servers we are interested in, and which categories to monitor.

To do that, you need to create a configuration file named `preprint-recommender-config.json` in the root of your forked repository.
This file should have the following structure:

```json
{
  "seedFolder": "./seed_papers",
  "arxivCategories": ["cs.AI", "cs.LG"],
  "biorxivCategories": ["bioinformatics", "genomics"],
}
```

You can customize the `arxivCategories` and `biorxivCategories` fields to match your research interests.
By removing one of the two fields, you can choose to monitor only one preprint server.

Once more, do not forget to push the configuration file to your repository.

## (Optional) Email notifications setup

If you want to receive email notifications with the daily recommendations, you need to set up an additional secret in your repository, which are used by the GitHub Actions workflow to send emails via SMTP.
In the following steps, we will use a Gmail account as an example. Other email providers should work similarly, for more information check [this GitHub action](https://github.com/dawidd6/action-send-mail).

To use Gmail, you need first to enable 2-Step Verification in your Google account (if not already done) and then create an [App Password](https://support.google.com/accounts/answer/185833?hl=en).
Then, follow these steps:

1. Go to the "Settings" tab of your forked repository.
2. Select "Secrets and variables" > "Actions".
3. Click on "New repository secret".
4. Add a new secret with the name `EMAIL_USERNAME` and set its value to your Gmail address.
5. Click on "New repository secret" again.
6. Add a new secret with the name `EMAIL_PASSWORD` and set its value to the App Password you created earlier.

With this configuration, you will receive an email (from your own Gmail address) every time the workflow runs, containing the daily recommendations.

## Running the workflow

The GitHub Actions workflow is set to run daily at 3 AM UTC by default.
You can modify the schedule by editing the `scheduled-run.yml` file located in the `.github/workflows` folder of your repository.
