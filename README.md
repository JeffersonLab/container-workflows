# container-workflows [![Docker](https://img.shields.io/docker/v/jeffersonlab/container-workflows?sort=semver&label=DockerHub)](https://hub.docker.com/r/jeffersonlab/container-workflows)
GitHub Action container workflows

## Reusable workflows

| Name                 | Description                      |
|----------------------|----------------------------------|
| [docker-description.yaml](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/docker-description.yaml) | Keep DockerHub README in-sync with GitHub |
| [docker-publish.yaml](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/docker-publish.yaml) | Publish Container image to DockerHub |
| [gh-release.yaml](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/gh-release.yaml) | Create a GitHub Release |

## How to use
This project uses it's own workflows in order to test them (the Dockerfile is just a demo/example).  Copy and paste one or more of the following files into your project `.github/workflows` directory and update parameters accordingly:

| Name                 | Description                      |
|----------------------|----------------------------------|
| [cd.yaml](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/cd.yaml) | Continuous Deployment of a Docker image with GitHub release |
| [dd.yaml](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/dd.yaml) | DockerHub Description sync |

Both workflows require the DOCKER_USERNAME and DOCKER_TOKEN secrets be defined in the calling project repo on GitHub.  The JLab organization license doesn't support org-level secrets at the moment.  The gh-release workflow is triggered by bumping the VERSION file.  

### Release notes from a pull request

By default, `gh-release` reads the merged pull request for the caller's release
commit and prepends its `## Release notes` section to GitHub's generated notes.
Use that section in the pull request that changes `VERSION`:

````markdown
## Release notes

### Highlights
Describe the changes users should know about.

### Upgrade steps
List any settings, database changes, or runtime upgrades required before deploying.

## Checks
Record validation here, outside the published notes.

## Attribution
Prepared-by: ...
````

The heading is case-sensitive. The section ends at the next level-one or
level-two heading, or the end of the description. Level-three subheadings,
horizontal rules, and fenced code blocks are preserved; headings inside fenced
code (such as shell comments) neither start nor end the section. Put checks and
attribution under a separate heading so they are not published. If there is no
matching merged PR (for example, a direct push), no section, or an empty section,
the workflow uses only GitHub's generated notes. There is no commit-message
fallback.

The lookup selects a merged PR whose merge commit, target repository, and target
branch match the release run; it does not combine notes from earlier PRs. Multiple
matching PRs or API failures stop the job before it publishes, so required upgrade
notes are not silently lost. A rerun reads the PR's current description.

Public repositories keep their existing `contents: write` caller permission. The
lookup tries the workflow token first; if GitHub rejects it with HTTP 403, it
retries the public endpoint without authentication. That fallback has GitHub's
lower unauthenticated rate limit. Private repositories must also grant
`pull-requests: read` on the calling release job:

```yaml
permissions:
  contents: write
  pull-requests: read
```

See GitHub's [commit-associated PR API permissions](https://docs.github.com/en/rest/commits/commits#list-pull-requests-associated-with-a-commit).
The reusable workflow does not request additional permissions itself. To disable
the lookup, set `notes-from: none` under the caller's `with:`; the default is
`notes-from: merge-request`. Other values fail validation. This input does not
disable GitHub's generated notes:

```yaml
jobs:
  release:
    uses: jeffersonlab/container-workflows/.github/workflows/gh-release.yaml@v2
    with:
      notes-from: none
    secrets: inherit
```

The workflow uses `softprops/action-gh-release@v3`, whose
[`body_path` input](https://github.com/softprops/action-gh-release/tree/v3#inputs)
is prepended to the generated notes. Rerunning the release job replaces the
release's notes, including any edits made by hand on GitHub. Callers using `@v2`
receive changes to these workflows only after a maintainer publishes the workflow
release and moves the `v2` tag.

The release-note tests run without API calls or publishing:

```bash
python3 -m venv /tmp/container-workflows-tests
/tmp/container-workflows-tests/bin/pip install -r tests/requirements.txt
/tmp/container-workflows-tests/bin/python -m unittest discover -s tests -v
```

## Version Notes
### v1
- The docker-publish workflow assumes there is a demo compose version specified in the file `compose.override.yaml`, so this file must exist in the caller repo.  The version is automatically bumped on release
- yaml files end with `.yml`
- Default build-arg of CUSTOM_CRT_URL=http://pki.jlab.org/JLabCA.crt 

 ### v2      
 - compose.override.yaml is not required, and you should use latest tag inside if you do use it.
 - yaml files end with `.yaml`
 - No default build-args are provided - you should embed defaults inside your Dockerfile

## Workflow Updates
Workflows are versioned in semver just as with regular software, however, the GitHub Action workflows convention is to reference a major version number such that backwards compatible minor and patch updates are received automatically.  This means a separate major tag such as `v1` must be moved after each release.  To move a major tag after a release execute (`v1` shown):

```
git tag -f v1
git push --tags -f
```

## See Also
- [Other workflows](https://github.com/search?q=org%3Ajeffersonlab+topic%3Agh-action-workflow&type=repositories)
- [Projects using this](https://github.com/search?q=org%3Ajeffersonlab+topic%3Acontainer-workflows&type=repositories)
