# Dimagi label-bot

label-bot is a GitHub bot that is used to manage labels on PRs and Issues. It has the following features:

## Pull Requests

* **auto-labels**: Add labels to PRs based on paths of files changed.
* **review**: (disabled) Add / remove labels to PRs when created / new files are pushed.
* **wip**: (disabled) Mark PR as pending if certain labels are present.

## Issues

* **triage**: (disabled) Add / remove labels to issues when they are created

## Commands
Commands can only be run by users who are 'collaborators' on the repository.

See https://github.com/dimagi/label-bot#commands

## Configuration
Configuration can be found in the `.github/labels.yml` file in the respective repository.