
# 🔧 Git Guide

Welcome to the Git Wiki 📘

This is a **beginner-friendly and practical guide** to help you get started with Git — the most widely used version control system in development today.

---

## 📑 What You’ll Learn

This guide covers:

- What Git is and why it’s useful
- Installing Git on your system
- Basic Git workflow: clone, commit, push, pull
- Working with branches
- Undoing mistakes and reviewing history

By the end, you’ll understand how to use Git for daily development tasks with confidence.

---

## 🛠️ Prerequisites

Before you begin, make sure you have:

- Git installed (use `git --version` to check)
- A basic understanding of the command line
- A GitHub or GitLab account (optional but recommended)

---

## 🗂️ Workflow Overview

Here’s the basic Git flow you'll learn:

- **Clone** – Copy a repository to your local machine  
- **Edit** – Make your changes  
- **Commit** – Save a snapshot of your work  
- **Push** – Send changes to the remote repo  
- **Pull** – Get the latest changes from the team  
- **Branch** – Work on features separately

---

## 🔐 Setting Up SSH for GitHub or GitLab

Before pushing or pulling code from your repositories, you need to set up **SSH authentication** so Git can securely connect to GitHub or GitLab without needing to type your password each time.

### 1️⃣ Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "balderamadexteralan@gmail.com"
# Generate a new SSH key with your email as a label
```

### 2️⃣ Verify Your SSH Keys

```bash
ls -al ~/.ssh
# Lists the files in your .ssh directory, if they exist
```

### 3️⃣ Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
# Start the SSH agent in the background
```

### 4️⃣ Add Your Key to the SSH Agent

```bash
ssh-add ~/.ssh/id_ed25519
# Add your newly created SSH key to the agent
```

### 5️⃣ Add SSH Key to GitHub/GitLab

Copy your SSH public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Then go to:

- **GitHub:** Settings → SSH and GPG keys → *New SSH key*  
- **GitLab:** Settings → SSH Keys → *Add new key*

Paste your key and save.

---

## ⚙️ Configure Git Identity

Once SSH is set up, configure your Git username and email. This will appear in your commits.

```bash
git config --global user.name "Dexter Alan Balderama"
git config --global user.email balderamadexteralan@gmail.com
```

---

## 📂 Sections of this Wiki

Navigate through the following pages in the sidebar:

[Install Git](https://github.com/dhiee1598/nexus-wiki/wiki/Git-Install)  
[Basic Git Commands](https://github.com/dhiee1598/nexus-wiki/wiki/Git-Basics)  
[Working with Branches](https://github.com/dhiee1598/nexus-wiki/wiki/Git-Branches)  
[Undo Changes](https://github.com/dhiee1598/nexus-wiki/wiki/Git-Undo)  
[Git Tips](https://github.com/dhiee1598/nexus-wiki/wiki/Git-Tips)

---

## 🚀 Why Use Git?

- **Tracks your work** – never lose progress  
- **Collaborative** – work with others efficiently  
- **Industry standard** – used everywhere from open source to enterprise  
- **Powerful tools** – branching, merging, rollback, and more

---