

# Table of Contents

| Task | Title |
|------|--------|
| 1 | [Generate SSH Keys](#task-1---generate-ssh-keys) |
| 2 | [Start the SSH Agent](#task-2---start-the-ssh-agent) |
| 3 | [Add the SSH Private Key](#task-3---add-the-ssh-private-key) |
| 4 | [Copy the Public SSH Key](#task-4---copy-the-public-ssh-key) |
| 5 | [Add SSH Key to GitHub](#task-5---add-ssh-key-to-github) |
| 6 | [Final Note](#final-note) |

---

# Task 1 - Generate SSH Keys

## Objective

Generate SSH public and private keys for GitHub authentication.

---

## Run the Following Command

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

> NOTE: Replace `"your_email@example.com"` with your actual email address.

---

## Example

```bash
ssh-keygen -t rsa -b 4096 -C "nadeem.siddiqi@nit.academy"
```

---

## Verify Your Git Username

Run:

```bash
git config user.name
```

## Example Output

```bash
mike.mill
```

---

## Another Example

```bash
ssh-keygen -t rsa -b 4096 -C "mike.mill@adptech.com"
```

---

# Task 2 - Start the SSH Agent

## Objective

Start the SSH authentication agent in the background.

---

## Run:

```bash
eval "$(ssh-agent -s)"
```

## Example Output

```bash
Agent pid 459
```

---

# Task 3 - Add the SSH Private Key

## Objective

Add your SSH private key to the SSH agent.

---

## Run:

```bash
ssh-add ~/.ssh/id_rsa
```

## Example Output

```bash
Identity added: /c/Users/nsidd/.ssh/id_rsa (mike.mill@adptech.com)
```

---

## IMPORTANT NOTE

If your SSH private key file has a different name such as `id_ed25519`, replace `id_rsa` with your actual key filename.

Example:

```bash
ssh-add ~/.ssh/id_ed25519
```

---

# Task 4 - Copy the Public SSH Key

## Objective

Copy the SSH public key so it can be added to GitHub.

---

## Run:

```bash
clip < ~/.ssh/id_rsa.pub
```

---

## Next Steps

1. Open **Notepad**
2. Press:

```text
