# 👋 Welcome to the Codeshipping

> * ❌ **Do not expose private repositories to the public under any circumstances** [Members only]

This document contains the **onboarding and contribution guidelines** for all members of the organization. Please read this carefully before starting development to ensure consistency, quality, and smooth collaboration.

---

## 📌 Purpose of This Document

* Help new contributors get started quickly
* Define a **standard workflow** for development and pull requests
* Ensure code remains **clean, extensible, and maintainable**
* Maintain a **consistent design and architecture pattern** across applications

---

## 🧑‍💻 Who Can Contribute

* Core maintainers
* Organization members
* Approved external contributors (via maintainer approval)

All contributors must follow the guidelines below.

---

## 🚀 Getting Started

### 1️⃣ Fork / Clone the Repository

If you are a member of the organization:

```bash
git clone https://github.com/<org-name>/<repo-name>.git
```

If you are an external contributor:

* Fork the repository
* Clone your fork locally

---

### 2️⃣ Create a New Branch (Mandatory)

⚠️ **Never work directly on `main` or `develop` branches.**

Create a feature or fix branch from the latest `develop` (or `main`, as applicable):

```bash
git checkout develop
git pull origin develop
git checkout -b feature/<short-description>
```

#### 🔖 Branch Naming Convention

* `feature/<feature-name>` → New features
* `fix/<bug-name>` → Bug fixes
* `refactor/<scope>` → Refactoring work
* `docs/<topic>` → Documentation updates

**Examples:**

* `feature/user-authentication`
* `fix/login-crash-android12`
* `refactor/network-layer`

---

## 🏗️ Development Guidelines

### ✅ Follow Existing Design & Architecture Patterns

Before writing new code:

* Study the **existing folder structure**
* Understand how features are currently implemented
* Reuse existing utilities, helpers, and abstractions

❗ **Do not introduce new patterns or libraries** unless:

* There is a strong technical reason
* It is approved by maintainers

---

### ♻️ Write Extensible & Maintainable Code

Follow these principles:

* **Single Responsibility Principle (SRP)**
* Avoid hardcoding values; use configs/constants
* Prefer composition over inheritance
* Keep functions and classes small and focused
* Write reusable and testable components

✔️ Good:

* Modular functions
* Clear interfaces
* Proper naming

❌ Avoid:

* God classes
* Duplicate logic
* Tight coupling

---

### 🎨 UI / Design Consistency (If Applicable)

* Follow the **current UI/UX design system**
* Reuse existing components/styles/themes
* Match spacing, typography, and color usage

If changes are required:

* Discuss with maintainers **before implementation**

---

## 🧪 Testing Requirements

Before raising a PR:

* Add/update unit tests where applicable
* Ensure all existing tests pass
  n```bash

# Example

npm test
./gradlew test

````

If tests are not applicable, clearly mention the reason in the PR description.

---

## 📝 Commit Guidelines

### ✔️ Commit Message Format

```text
<type>: <short description>
````

**Types:**

* `feat`: New feature
* `fix`: Bug fix
* `refactor`: Code refactoring
* `docs`: Documentation
* `test`: Tests
* `chore`: Tooling / configs

**Examples:**

* `feat: add auto-reply scheduler`
* `fix: crash on android 11 startup`

---

## 🔀 Raising a Pull Request (PR)

### 1️⃣ Push Your Branch

```bash
git push origin feature/<feature-name>
```

---

### 2️⃣ Create a Pull Request

* Base branch: `develop` (unless specified otherwise)
* Fill in the PR template completely

### 📋 PR Description Must Include

* **What** changes were made
* **Why** the change is needed
* Screenshots / videos (for UI changes)
* Related issue/ticket (if any)

---

### 3️⃣ PR Checklist (Before Submitting)

* [ ] Code follows existing architecture
* [ ] No unnecessary files or logs added
* [ ] Tests added or updated
* [ ] Build passes locally
* [ ] Code is properly formatted

---

## 👀 Code Review Process

* At least **one maintainer approval** is required
* Address all review comments
* Do not force-push unless requested

Once approved, a maintainer will merge the PR.

---

## 🚫 What NOT to Do

* ❌ Push directly to `main` / `develop`
* ❌ Merge your own PR
* ❌ Introduce breaking changes without discussion
* ❌ Ignore code review feedback
* ❌ Do not expose private repositories to the public under any circumstances [Members only]

---

## 📚 Documentation Updates

If your change affects usage or behavior:

* Update README / docs
* Add comments where logic is complex

---

## 🤝 Need Help?

* Check existing issues and PRs
* Ask questions in discussions or team channels
* Reach out to maintainers

---

## 🙌 Thank You

Thank you for contributing! Following these guidelines helps keep the codebase clean, scalable, and enjoyable to work with.

Happy coding 🚀
