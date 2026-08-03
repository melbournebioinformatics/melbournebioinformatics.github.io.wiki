## Quickstart

**To create a Markdown-based workshop, use [the Markdown template](https://github.com/melbournebioinformatics/workbench-template-md).**

**To create an RMarkdown-based workshop, use [the RMarkdown template](https://github.com/melbournebioinformatics/workbench-template-rmd).**
RMarkdown workshops allow execution and compilation of code to render the final workshop website.

On the template repository, **click "Use this template"** on the top-right corner.

## Workshop development guide

### Setup

To develop a new workshop, you will need the following:

- [Create a GitHub account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)
- [Set up SSH credentials](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

We recommend doing the following through [conda](https://www.anaconda.com/docs/getting-started/miniconda/install)/[miniforge](https://github.com/conda-forge/miniforge):
- [Install pandoc](https://pandoc.org/installing.html)
- [Install git](https://git-scm.com/downloads)

After that:
- [Install RStudio](https://posit.co/download/rstudio-desktop/)
- On the RStudio console, install `pak`:
    ```r
    install.packages("pak")
    ```
- Install the build toolchain with it:
    ```r
    options(repos = c(
        carpentries = "https://carpentries.r-universe.dev",
        CRAN        = "https://cloud.r-project.org"
    ))

    pak::pak(c("sandpaper", "pegboard", "tinkr"))
    pak::pak("melbournebioinformatics/uom-varnish")   # installs under the package name `varnish`
    ```
- Grant sandpaper permission to manage the lesson package cache, once per machine:
    ```r
    sandpaper::use_package_cache(prompt = FALSE)
    ```

We use `pak` rather than `devtools`, which has been split up and superseded. `pak` installs from
CRAN, r-universe and GitHub with the same call and resolves system requirements for you.

`uom-varnish` is our fork of the Carpentries `varnish` theme and keeps the upstream package name,
so it replaces `varnish` in your library rather than sitting next to it.

> ⚠️ **Do not run `renv::init()` or `renv::activate()` in a lesson repository.** sandpaper manages
> its own renv profile and is not meant to be activated. Doing this writes a root `.Rprofile` that
> hijacks every R session in the repo and makes `sandpaper` appear to disappear. See
> [Renv and dependencies](Renv-and-dependencies.md).

When in doubt, follow the [Carpentries Workbench development guide](https://carpentries.github.io/workbench-dev/setup.html), but note that we use the fork `uom-varnish`, rather than the original Carpentries `varnish`.

**You should be good to go! ✅**

### Creating a new workshop

To create a new workshop, select one of the two templates:
- [the Markdown template](https://github.com/melbournebioinformatics/workbench-template-md).
- [the RMarkdown template](https://github.com/melbournebioinformatics/workbench-template-rmd).

If you are workshop contains text only and minimal code, use the pure Markdown template. If your workshop contains code, plots, functions, and so on, use the RMarkdown template. It can accommodate other languages, eg Python.

When you have selected a template, click the "Use this template" and "Create a new repository" button on the top-right corner of the screen.

![](./img/use-this-template.png)

Select a name for your new workshop. We recommend names to be **lowercase, with dashes (`-`) separating words.** Picking a good name can be difficult, but a good guideline is to include **the main topic**, and either the focus or the technical level of the tutorial. In this case, we went with the latter, resulting in "intro-to-git" (technical level + main topic).

Your new workshop may be either public or private. You can create it as a private, and change it to public later after you've done some work on it.

![](./img/create-new-repo.png)

After you've created your new repository, [clone the repository locally](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository):

![](./img/cloning.png)

After you've cloned the repository, open RStudio, go on "File" > "Open Project...", navigate to the repository you've cloned, and open the `FIXME.Rproj` file.

![](./img/open-project.png)

On RStudio, open a Terminal window and use Git to rename the project file to your repository name:

```bash
git mv FIXME.Rproj intro-to-git.Rproj
git commit -m "Rename Rproj"
git push
```

![](./img/rename-rproj.png)

Double click the renamed project file on the "Files" pane in the bottom right to reload the project.

Run `sandpaper::serve()` on the RStudio console, and it should build the website and serve it at [`http://127.0.0.1:4321`](http://127.0.0.1:4321).

![](./img/sandpaper-serve.png)

If you go to [`http://127.0.0.1:4321`](http://127.0.0.1:4321) on your browser, it should be displaying the workshop website.

![](./img/localhost.png)

**You can now start working locally on this new workshop! ✅**

### Developing a new workshop

There are a couple of things to know when working on a new workshop:
- the `config.yaml` file contains the main configuration for the workshop. **This is a good starting point.** Edit the FIXME values in this file to reflect your new workshop.
- the `episodes/` directory contains the bulk of content of the workshop. **Most of the work will be done here.**
- Workshops, also referred to as "Lessons", are divided into **episodes.** Episodes are chunks of content that are used to structure the workshop. Episodes should be somewhere between 15-45 minutes long, and not longer than 60 minutes. Every episode should have **questions**, **learning objectives**, and **keypoints** that guide the content of the episode. The former two go at the start of the episode, and the latter goes at the end.

### Dependencies and renv

If your workshop uses the R Markdown template, its episodes execute code, and the packages they
need are pinned in `renv/profiles/lesson-requirements/renv.lock`. sandpaper builds and updates
that file for you: add `library(thepackage)` to an episode, rebuild, and commit the changed
lockfile. You never call renv directly, and you never activate it.

Read [Renv and dependencies](Renv-and-dependencies.md) before you touch anything under `renv/`.
It also covers running **Python** chunks in an R Markdown lesson via `reticulate`.

You don't have to worry about most of the other files for now. For a more comprehensive guide on how to develop lessons, see the links below:
- [Sandpaper docs (general documentation)](https://carpentries.github.io/sandpaper-docs/episodes.html)
- [Sandpaper component style](https://carpentries.github.io/sandpaper-docs/component-guide.html)
- [How the Workbench works](https://carpentries.github.io/workbench/workflow-guide.html)
- [Renv and dependencies](Renv-and-dependencies.md) (ours: package management, Python via reticulate, troubleshooting)