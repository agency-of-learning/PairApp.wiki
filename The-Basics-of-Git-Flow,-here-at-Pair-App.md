

## Setting Up SSH and Cloning a GitHub Repository:

We recommend referencing [the official github documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account), but here is a quick reference for how to setup SSH with your github account.

### Setting Up SSH:
SSH (Secure Shell) is a way to securely connect to remote servers like GitHub.

1. **Generate SSH Key:** Open your terminal (command prompt on Windows) and type:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Press Enter to generate your SSH key pair. You can leave the passphrase empty or set one for extra security.

2. **Add Public Key to GitHub:** Once your key is generated, you'll find it in your home directory under .ssh. Open the public key file (with .pub extension) using a text editor, copy its content. Then, go to your GitHub account settings > SSH and GPG keys > New SSH Key, and paste your public key.

### Cloning a Repository:
Cloning a repository means copying it from GitHub to your local computer.

1. **Get Repository URL:** On the GitHub repository page, click the green "Code" button and copy the SSH URL.
2. **Open Terminal:** Open your terminal again.
3. **Choose Location:** Navigate to the directory where you want to store the cloned repository using the cd command.
4. **Clone Repository:** In the terminal, type:
```bash
git clone git@github.com:agency-of-learning/PairApp.git
```

## Basics of Branching, Pulling, and Pushing Branches:

### Branching:

Branches allow you to work on different parts of a project without interfering with the main codebase.

#### Creating a Branch: 

In your terminal, navigate to your repository's directory. To create a new branch named new-feature, type:

```bash
git checkout -b new-feature
```

I typically like the convention of prefixing my branches with the issue number so that I can quickly reference it when I'm opening a pull request later, but branch names are personal preferences.

#### Pulling and Pushing Branches:

Pushing means sending your changes to GitHub, and pulling is bringing changes from GitHub to your local repository.

**Push a Branch:** After making changes, you push your branch to GitHub with:
```bash
git push origin new-feature
```

**Pull Changes:** To get the latest changes from GitHub, use:
```
git pull origin main
```


## Opening a Pull Request (PR):

A Pull Request is a way to propose your changes for review and inclusion in the main project. The process to create a pull request typically follows this flow:

1. **Create a Pull Request:** On GitHub, go to your repository and click the "Pull Requests" tab > "New Pull Request."
2. **Choose Branches:** Select the base branch (where you want to merge your changes) and compare branch (the branch with your changes).
3. **Review Changes:** Give your Pull Request a title and description explaining your changes. You can also assign reviewers. Click "Create Pull Request."
4. **Discuss and Revise:** Reviewers will comment on your changes. You can make additional commits to address feedback.
5. **Merge Pull Request:** Once reviewers are satisfied, and any conflicts are resolved, click the "Merge Pull Request" button.
