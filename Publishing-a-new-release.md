# Publishing a new release

## Tagging a new release

### Locally

Set your working directory to the `main` branch:

```bash
git checkout main
```

Then pull the latest changes:

```bash
git pull
```

Next, we need to update the package version using [semantic versioning](https://semver.org/).

Semantic versioning follows certain rules such as:

| Breaking changes | New features | Improvements or bugfixes |
| :--------------: | :----------: | :----------------------: |
|      Major       |   . Minor    |         . Patch          |

```bash
npm version <major|minor|patch>
```

> If you decide on a major version, please ensure the migration is described as easily as possible.

Then push to GitHub along with the tags:

```bash
git push && git push --tags
```

### GitHub

Now that we've tagged a new version, we can head to GitHub and navigate to the **releases** page.

-   Create a new draft by clicking on the **Draft a new release** button
-   In the **Choose a tag** dropdown, select the version you've just tagged and pushed to GitHub
-   In the title input, enter a tag name that matches the one you pushed (e.g. v0.4.1)
-   Select the _main_ branch as the **target**
-   Write down the changelog for the release in the textarea using the following template:

```text
## Breaking changes
- ...
- ...
### How to migrate component XY
Nice description of what needs to be done to migrate from previous major to this version.

## New features
- ...
- ...

## Improvements
- ...
- ...

## Bugfixes
- ...
- ...
```

-   Click on **Save draft** to save a draft to publish it later or **Publish release** to publish it immediately