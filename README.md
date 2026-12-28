# configure-pages

A GitHub Action to enable Pages and extract various metadata about a site. It can also be used to configure various static site generators we support as [starter workflows][starter-workflows].

See [`set-pages-config.js`](src/set-pages-config.js) for more details on how we configure static site generators to work "out of the box" with GitHub Pages.

# Usage

Use this action in a build job to read the site URL and base path. In the
repository's Pages settings, [select GitHub Actions as the publishing source][publishing-source]
before running the workflow.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      pages: read
    steps:
      - name: Configure GitHub Pages
        id: pages
        uses: actions/configure-pages@v6
      - name: Read the site URL
        env:
          SITE_URL: ${{ steps.pages.outputs.base_url }}
        run: printf '%s\n' "$SITE_URL"
```

Grant `contents: read` if the job also checks out the repository. For a full
workflow that uploads and deploys a build, see the [Pages starter workflows][starter-workflows].

## Inputs

| Input | What it does |
| --- | --- |
| `static_site_generator` | Optionally updates a checked-out configuration for `nuxt`, `next`, `gatsby`, or `sveltekit`. Leave it unset to read site metadata without editing a configuration file. |
| `generator_config_file` | Overrides the configuration path when a generator is selected. The action looks for the generator's usual configuration file in the workspace by default. |
| `token` | Token for the Pages API. Defaults to `github.token`. |
| `enablement` | Defaults to `false`. Set it to `true` to try to create a Pages site when one cannot be read. Supply a separate token meeting the [Create a GitHub Pages site permissions][create-site]. The built-in `GITHUB_TOKEN` cannot create a site. |

## Outputs

For a project site at `https://octocat.github.io/my-repo/`, the action returns:

| Output | Value |
| --- | --- |
| `base_url` | `https://octocat.github.io/my-repo` |
| `origin` | `https://octocat.github.io` |
| `host` | `octocat.github.io` |
| `base_path` | `/my-repo` (empty for a site at the domain root) |

Version 6 runs on Node.js 24. Self-hosted runners require
[Actions Runner v2.327.1][runner-release] or later.

# Release instructions

In order to release a new version of this Action:

1. Locate the semantic version of the [upcoming release][release-list] (a draft is maintained by the [`draft-release` workflow][draft-release]).

2. Publish the draft release from the `main` branch with semantic version as the tag name, _with_ the checkbox to publish to the GitHub Marketplace checked. :ballot_box_with_check:

3. After publishing the release, the [`release` workflow][release] will automatically run to create/update the corresponding the major version tag such as `v0`.

   ⚠️ Environment approval is required. Check the [Release workflow run list][release-workflow-runs].

# License

The scripts and documentation in this project are released under the [MIT License](LICENSE).

<!-- references -->
[publishing-source]: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow
[create-site]: https://docs.github.com/en/rest/pages/pages#create-a-github-pages-site
[runner-release]: https://github.com/actions/runner/releases/tag/v2.327.1
[starter-workflows]: https://github.com/actions/starter-workflows/tree/main/pages
[release-list]: https://github.com/actions/configure-pages/releases
[draft-release]: .github/workflows/draft-release.yml
[release]: .github/workflows/release.yml
[release-workflow-runs]: https://github.com/actions/configure-pages/actions/workflows/release.yml
