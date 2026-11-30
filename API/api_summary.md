# API Summary

## What is a REST API?

A REST API allows different software applications
to communicate with each other over the internet.
It uses HTTP methods to exchange data.

## HTTP Status Codes

- 200: Request successful.
- 404: Requested resource not found.

## jq Filter

Filter used:

cat API/github_profile.json | jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'

- name: GitHub user's name.
- repos: Number of public repositories.
- followers: Number of followers.
- joined: Account creation date.
