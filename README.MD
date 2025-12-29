# Makefile for GitHub Operations

A Makefile for managing GitHub operations from the command line. This tool simplifies creating and managing GitHub repositories, handling commits, and pushing changes.
Features

## Features

- Create public or private GitHub repositories
- Initialize local git repositories
- Configure local git user information
- Generate commit messages interactively
- Push and pull changes
- Manage git credentials
- Test GitHub authentication

## Prerequisites

- Git
- Make
- GitHub account with a Personal Access Token (PAT)

# Quick Start

```bash
# Copy the template files:
cp .env.github.example .env.github

# Edit .env.github with your credentials:
nano .env.github

#Initialize a new repository:
make -f Makefile.github init

```

## Token Requirements

Create a Personal Access Token with these scopes:
-repo (Full control of private repositories)
- Optional: workflow, delete_repo

## Usage

### Basic Commands

```bash
# Initialize a new repository (local + GitHub)
make -f Makefile.github init

# Initialize local repository only
make -f Makefile.github init-local

# Create a private repository
make -f Makefile.github create-repo-private

# Set up git credentials
make -f Makefile.github setup-credentials

# Add changes and commit
make -f Makefile.github add
make -f Makefile.github commit m="feat: add new feature"

# Push changes
make -f Makefile.github push

# Pull changes
make -f Makefile.github pull

```

### Advanced Commands

```bash

# Generate commit message interactively
make -f Makefile.github generate-commit-msg

# Show current configuration
make -f Makefile.github show-config

# Test GitHub authentication
make -f Makefile.github test-auth

# Set up remote for existing repo
make -f Makefile.github setup-remote

# Sync (pull then push)
make -f Makefile.github sync

```


