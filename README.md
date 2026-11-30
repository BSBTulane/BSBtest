# This Beautiful Sisterhood

A digital recovery project cataloging Black women writers excluded from the Woman's Department of the 1884  
New Orleans World's Fair. Built on the CollectionBuilder-GH template described below.

**New to this repo?** Start with the [Site Editing Guide](docs/site-editing-guide.md) for how pages, styling,  
and data fit together, and [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow and conventions.

---

# CollectionBuilder-GH

A project to generate a free and simple digital collection site using [GitHub Pages](https://pages.github.com/) given:

- a CSV of collection metadata
- a folder of JPEG images, PDF documents, MP3s, or links to videos hosted on YouTube or Vimeo

Visit the [demo site](https://collectionbuilder.github.io/collectionbuilder-gh/).

## Build a Digital Collection

Gather your digital objects together and create your metadata using the [CollectionBuilder-GH Metadata Template](https://docs.google.com/spreadsheets/d/1Uv9ytll0hysMOH1j-VL1lZx6PWvc1zf3L35sK_4IuzI/copy) and [metadata docs](https://collectionbuilder.github.io/cb-docs/docs/metadata/gh_metadata/).

Then click the green "use this template" button to create your repository, and add your metadata and configure the repository to fit your collection and settings following the [CollectionBuilder Docs](https://collectionbuilder.github.io/cb-docs/).

Please feel free to ask questions in the main [CollectionBuilder discussion forum](https://github.com/CollectionBuilder/collectionbuilder.github.io/discussions).

**Note:**  
Since CollectionBuilder-GH uses [GitHub Pages](https://pages.github.com/), it is only suitable for small collections, with lower resolution images.  
GitHub repositories are limited to 1GB.  
For larger collections or those that require more customization, check out the [CollectionBuilder-CSV](https://github.com/CollectionBuilder/collectionbuilder-csv) template.

## CollectionBuilder-GH Quick Tutorial

Follow the [CollectionBuilder-GH Walkthrough](https://collectionbuilder.github.io/cb-docs/docs/walkthroughs/gh-walkthrough/) to set up a collection quickly using demo metadata and objects.

- [Demo Metadata](https://docs.google.com/spreadsheets/d/1x48Te3duPAxh53foEihQVKTfCKUjaCCbH7TrMMd_yU4/copy)
- [Demo Objects](https://www.lib.uidaho.edu/collectionbuilder/demo-objects.zip)

## Teaching and Learning with CollectionBuilder-GH

CollectionBuilder-GH is intended as a simple template for hands-on teaching about digital libraries.  
It can be used in a workshop setting to take participants through digitization and metadata creation, to having a live collection site hosted on GitHub.

CollectionBuilder-GH aims to be well documented and easy to configure by following the documentation, with the potential to scaffold learning of a multitude of transferable digital and data skills.  
A project in "minimal computing", it provides a depth of learning opportunities, allowing users to take complete ownership over the project and make their work open to the world.

Learn about:

- Git and GitHub basics
- [Markdown](https://guides.github.com/features/mastering-markdown/), plaintext writing and content creation
- HTML, CSS, and JavaScript literacy
- command line literacy
- GitHub collaboration and project management
- [Jekyll](https://jekyllrb.com/) basics
- working in the Open, open source and open data
- digital libraries concepts such as "collections as data", minimal computing, data-driven design

> We prefer commonly understood formats (such as CSV spreadsheets over YAML), and convention over configuration (follow the example over learn all the options).

----------

## CollectionBuilder

<https://collectionbuilder.github.io/>

CollectionBuilder is a project of University of Idaho Library's [Digital Initiatives](https://www.lib.uidaho.edu/digital/) and the [Center for Digital Inquiry and Learning](https://cdil.lib.uidaho.edu) (CDIL) following the [Lib-Static](https://lib-static.github.io/) methodology.  
Powered by the open source static site generator [Jekyll](https://jekyllrb.com/) and a modern static web stack, it puts collection metadata to work building beautiful sites.

The basic theme is created using [Bootstrap](https://getbootstrap.com/).  
Metadata visualizations are built using open source libraries such as [DataTables](https://datatables.net/), [Leafletjs](http://leafletjs.com/), [Spotlight gallery](https://github.com/nextapps-de/spotlight), [lazysizes](https://github.com/aFarkas/lazysizes), and [Lunr.js](https://lunrjs.com/).  
Object metadata is exposed using [Schema.org](http://schema.org) and [Open Graph protocol](http://ogp.me/) standards.

Questions can be directed to **collectionbuilder.team@gmail.com**

## License

CollectionBuilder documentation and general web content is licensed [Creative Commons Attribution-ShareAlike 4.0 International](http://creativecommons.org/licenses/by-sa/4.0/).  
This license does *NOT* include any objects or images used in digital collections, which may have individually applied licenses described by a "rights" field.  
CollectionBuilder code is licensed [MIT](https://github.com/CollectionBuilder/collectionbuilder-csv/blob/master/LICENSE).  
This license does not include external dependencies included in the `assets/lib` directory, which are covered by their individual licenses.

---

# Website Maintenance and Local Development

This section explains how to download, update, and run the **This Beautiful Sisterhood** website locally on a Mac.

The project repository is:

<https://github.com/thisbeautifulsisterhood/BSBtest>

The website is built with **Jekyll**, which uses **Ruby**. Most installation steps only need to be completed once. After the initial setup, maintaining and running the website locally requires only a few commands.

The current development version of the website is maintained on the `kiet` branch.

## One-Time Setup on macOS

### 1. Open Terminal

On a Mac:

1. Press **Command + Space** to open Spotlight.
2. Type **Terminal**.
3. Press **Enter**.

Commands in this guide should be entered **one line at a time**. After entering a command, press **Enter** and wait for it to finish before entering the next command.

If an online tutorial displays a `$` before a command, do not copy the `$`. It represents the Terminal prompt.

### 2. Check That Git Is Installed

Git is used to download and work with the GitHub repository.

Run:

```bash
git --version
```

If Git is installed, Terminal should display something similar to:

```text
git version 2.x.x
```

If macOS says that developer tools are required, run:

```bash
xcode-select --install
```

Complete the installation and reopen Terminal.

Then check again:

```bash
git --version
```

### 3. Check Homebrew

[Homebrew](https://brew.sh/) is a package manager used to install development software on macOS.

Check whether Homebrew is installed:

```bash
brew --version
```

If Terminal displays a Homebrew version number, continue to the next step.

If Terminal says:

```text
brew: command not found
```

Homebrew may either need to be installed or may not yet be included in the Terminal's `PATH`.

If Homebrew was just installed, review the **Next steps** shown at the end of the Homebrew installation and run the commands provided there.

On most newer Apple Silicon Macs, Homebrew is installed under:

```text
/opt/homebrew
```

After completing the Homebrew setup, close Terminal, reopen it, and check again:

```bash
brew --version
```

### 4. Install Ruby

macOS includes an Apple-provided system version of Ruby. This project should instead use a separate Ruby installation.

Install `chruby` and `ruby-install` through Homebrew:

```bash
brew install chruby ruby-install
```

Then install Ruby:

```bash
ruby-install ruby 3.4.1
```

After installation, configure Terminal to recognize the new Ruby installation.

Run these commands **one at a time**:

```bash
echo "source $(brew --prefix)/opt/chruby/share/chruby/chruby.sh" >> ~/.zshrc
```

```bash
echo "source $(brew --prefix)/opt/chruby/share/chruby/auto.sh" >> ~/.zshrc
```

```bash
echo "chruby ruby-3.4.1" >> ~/.zshrc
```

Close Terminal completely and reopen it.

Check the Ruby version:

```bash
ruby -v
```

You should see something beginning with:

```text
ruby 3.4.1
```

You can also check which Ruby installation is active:

```bash
which ruby
```

It should not normally return:

```text
/usr/bin/ruby
```

If it does, Terminal is still using Apple's system Ruby.

### 5. Install Bundler

Bundler manages the Ruby dependencies used by the project.

Install Bundler:

```bash
gem install bundler
```

Then verify that it is available:

```bash
bundle --version
```

You should see something similar to:

```text
Bundler version ...
```

## Download the Repository

### If the Repository Is Already on Your Computer

If you already have a `BSBtest` folder on your Mac, **do not clone the repository again**.

Continue to the section titled **Open the Repository in Terminal**.

### If You Have Not Yet Cloned the Repository

For example, to store the project in your Documents folder:

```bash
cd ~/Documents
```

Clone the repository:

```bash
git clone https://github.com/thisbeautifulsisterhood/BSBtest.git
```

You should then have a folder structure similar to:

```text
Documents
└── BSBtest
```

## Open the Repository in Terminal

Terminal must be operating inside the `BSBtest` folder before the project commands will work.

If the repository is in your Documents folder:

```bash
cd ~/Documents/BSBtest
```

If the repository is stored somewhere else and you do not know the full path, you can use Finder:

1. Type `cd ` into Terminal, including the space after `cd`.
2. Do not press Enter yet.
3. Open Finder.
4. Locate the `BSBtest` folder.
5. Drag the folder into the Terminal window.
6. Press **Enter**.

Confirm your current directory:

```bash
pwd
```

The path should end in:

```text
BSBtest
```

You can also list the files:

```bash
ls
```

You should see files and folders such as:

```text
Gemfile
_config.yml
assets
pages
_data
_includes
_layouts
```

The most important check is that you are inside the directory containing the project's `Gemfile`.

## Work With the Development Branch

### Download the Latest Branch Information

Run:

```bash
git fetch --all
```

To see all available branches:

```bash
git branch -a
```

You should see branches including something similar to:

```text
main
remotes/origin/kiet
```

or a local `kiet` branch if it has already been created.

### Switch to the `kiet` Branch

Run:

```bash
git switch kiet
```

If successful, Git should display something similar to:

```text
Switched to branch 'kiet'
```

Confirm the active branch:

```bash
git branch --show-current
```

The result should be:

```text
kiet
```

### If `git switch kiet` Says the Branch Does Not Exist

Run:

```bash
git fetch origin
```

Then:

```bash
git switch --track origin/kiet
```

Confirm again:

```bash
git branch --show-current
```

The result should be:

```text
kiet
```

## Get the Latest Website Changes

Before beginning work, make sure you are on the `kiet` branch and download the latest changes:

```bash
git pull origin kiet
```

This ensures that your local copy matches the most recent version pushed to GitHub.

## Install Project Dependencies

From inside the `BSBtest` directory, run:

```bash
bundle install
```

Bundler reads the project's `Gemfile` and installs the Ruby libraries required by the website.

You generally only need to run `bundle install`:

- during the initial setup;
- if the `Gemfile` changes;
- if Git indicates that Ruby dependencies have changed;
- or if Jekyll reports that a required gem is missing.

## Run the Website Locally

From inside the `BSBtest` directory, run:

```bash
bundle exec jekyll serve
```

Jekyll will build the website and start a local web server.

Near the end of the Terminal output, you should see something similar to:

```text
Server address: http://127.0.0.1:4000/
```

or:

```text
Server address: http://localhost:4000/
```

Open a web browser and visit:

<http://127.0.0.1:4000>

You should now see the local copy of the Beautiful Sisterhood website.

Running the site locally does **not** change the public website. It only creates a local preview on your computer.

## Keep the Local Server Running

While viewing the local website, keep the Terminal window running:

```bash
bundle exec jekyll serve
```

If you close that Terminal window or stop the Jekyll process, the website at `127.0.0.1:4000` will stop working.

## Stop the Local Website

When you are finished, return to the Terminal window where Jekyll is running and press:

```text
Control + C
```

On a Mac, this is **Control**, not **Command**.

## Running the Website After the Initial Setup

After Homebrew, Ruby, Bundler, and the project dependencies have been installed, you do **not** need to repeat the full setup process.

For normal maintenance, use the following workflow.

### 1. Open Terminal

### 2. Go to the Repository

For example:

```bash
cd ~/Documents/BSBtest
```

Use the actual repository location if it is stored elsewhere.

### 3. Switch to the Development Branch

```bash
git switch kiet
```

Confirm:

```bash
git branch --show-current
```

It should return:

```text
kiet
```

### 4. Download the Latest Changes

```bash
git pull origin kiet
```

### 5. Run the Website

```bash
bundle exec jekyll serve
```

### 6. Open the Local Website

Visit:

<http://127.0.0.1:4000>

For normal use, the complete sequence is usually:

```bash
cd ~/Documents/BSBtest
git switch kiet
git pull origin kiet
bundle exec jekyll serve
```

## Build the Website Without Starting a Local Server

To confirm that Jekyll can build the website successfully without running the local server:

```bash
bundle exec jekyll build
```

A successful build will display output similar to:

```text
Generating...
done
```

The generated website files are placed in:

```text
_site/
```

Do **not** manually edit files inside `_site/`. They are generated automatically from the project source files and will be replaced whenever Jekyll builds the site again.

## Optional Live Reload

Jekyll can automatically refresh the site while files are being edited.

Instead of:

```bash
bundle exec jekyll serve
```

run:

```bash
bundle exec jekyll serve --livereload
```

Jekyll will rebuild the site when project files change and will attempt to refresh the browser automatically.

## Troubleshooting

### `bundle: command not found`

Bundler is not available in the currently active Ruby installation.

Check Ruby:

```bash
ruby -v
```

Install Bundler:

```bash
gem install bundler
```

Then check:

```bash
bundle --version
```

### `brew: command not found`

Homebrew is either not installed or its `PATH` setup was not completed.

Close and reopen Terminal first.

If the command still does not work, review the **Next steps** shown during the Homebrew installation.

Then check:

```bash
brew --version
```

### Ruby Shows `/usr/bin/ruby`

Check which Ruby installation is active:

```bash
which ruby
```

If the result is:

```text
/usr/bin/ruby
```

Terminal is using Apple's system Ruby.

Close and reopen Terminal first.

Then run:

```bash
chruby
```

You should see the Ruby installation you created, for example:

```text
ruby-3.4.1
```

Activate it:

```bash
chruby ruby-3.4.1
```

Then check:

```bash
ruby -v
```

and:

```bash
which ruby
```

again.

### `Could not locate Gemfile`

This usually means Terminal is in the wrong directory.

Check your current location:

```bash
pwd
```

Then list the files:

```bash
ls
```

Make sure you are inside the main:

```text
BSBtest
```

directory and that `Gemfile` appears in the file list.

Then run:

```bash
bundle install
```

again.

### `git switch kiet` Does Not Work

First update the repository's branch information:

```bash
git fetch --all
```

Then display all branches:

```bash
git branch -a
```

If you see:

```text
remotes/origin/kiet
```

but do not have a local `kiet` branch, run:

```bash
git switch --track origin/kiet
```

### Git Says Local Changes Would Be Overwritten

Do **not** force Git to delete the changes.

First run:

```bash
git status
```

Git will show which files have been changed.

If you made edits that need to be preserved, stop before switching branches or pulling changes. Commit or otherwise preserve those changes before continuing.

### Jekyll Says a Gem Is Missing

Run:

```bash
bundle install
```

Then restart Jekyll:

```bash
bundle exec jekyll serve
```

### Port 4000 Is Already in Use

Another Jekyll process may still be running.

Find the previous Terminal window and press:

```text
Control + C
```

Alternatively, run the site on another port:

```bash
bundle exec jekyll serve --port 4001
```

Then open:

<http://127.0.0.1:4001>

### Changes Do Not Appear in the Browser

First check that Jekyll rebuilt successfully in Terminal.

Then perform a hard refresh in Chrome on a Mac:

```text
Command + Shift + R
```

If necessary, stop Jekyll:

```text
Control + C
```

and restart it:

```bash
bundle exec jekyll serve
```

## Quick Reference

### First-Time Setup

```bash
git --version
brew --version
brew install chruby ruby-install
ruby-install ruby 3.4.1
echo "source $(brew --prefix)/opt/chruby/share/chruby/chruby.sh" >> ~/.zshrc
echo "source $(brew --prefix)/opt/chruby/share/chruby/auto.sh" >> ~/.zshrc
echo "chruby ruby-3.4.1" >> ~/.zshrc
```

Close and reopen Terminal, then:

```bash
ruby -v
gem install bundler
bundle --version
```

If the repository has not yet been downloaded:

```bash
cd ~/Documents
git clone https://github.com/thisbeautifulsisterhood/BSBtest.git
cd BSBtest
```

Then:

```bash
git fetch --all
git switch kiet
bundle install
bundle exec jekyll serve
```

Open:

<http://127.0.0.1:4000>

### Normal Maintenance Workflow

```bash
cd ~/Documents/BSBtest
git switch kiet
git pull origin kiet
bundle exec jekyll serve
```

Then open:

<http://127.0.0.1:4000>

Press **Control + C** when finished.
