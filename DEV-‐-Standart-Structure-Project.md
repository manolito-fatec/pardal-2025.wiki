# Standard Structure for Project Patterns

---

# 1. Introduction

This documentation describes the standards for software development within the team, ensuring consistency, quality, and efficient collaboration. Such standards are flexible and can be adjusted to adapt to the team's profile and behavior throughout development.

---

# 2. Branch Creation Standard

We use the Git Flow-based workflow, organizing branches as follows:

## 2.1 Branch Structure

- **main**: Contains only stable versions ready for production.
- **develop**: Main development branch, where new features are integrated.
- **feature branches (working branches)**: Used for developing new features.
- **release branches**: Created from develop to prepare versions for production.
- **hotfix branches**: Created from main to fix critical issues in production.
- **bugfix branches**: Created from develop to fix bugs detected during development.

## 2.2 Branch Naming Convention

Branches follow the pattern below, in English:

```

(commit-type)/idXXX/short-description

````

**Examples:**
- `feat/id123/google-authentication`
- `bugfix/id124/fix-login-error`
- `hotfix/id125/fix-prod-bug`
- `release/id126/version-1.2.0`

---

# 3. Commit Creation Standard

We adopt the Conventional Commits format, using the GITMOJI standard to categorize commits visually.

| Type (Keyword) | Gitmoji | Usage Example |
|---|---|---|
| feat | ✨ | ✨ (feat): add user authentication |
| fix | 🐛 | 🐛 (fix): button alignment in mobile |
| docs | 📝 | 📝 (docs): update API examples |
| style | 🎨 | 🎨 (style): format CSS files |
| refactor | ♻️ | ♻️ (refactor): simplify login logic |
| perf | ⚡ | ⚡ (perf): optimize image loading |
| test | ✅ or 🧪 | ✅ (test): add login unit tests |
| chore | 🔧 or ⚰️ | 🔧 (chore): update dependencies |
| build | 📦 | 📦 (build): upgrade webpack config |
| ci | 💚 | 💚 (ci): fix GitHub Actions workflow |
| merge | 🔀 | 🔀 (merge): 'feat/id123/login-screen' |
| revert | ⏪ | ⏪ (revert): remove experimental feature |
| security | 🔒 | 🔒 (security): patch SQL injection |
| breaking | 💥 | 💥 (feat!): remove deprecated API |

## 3.1 gitmoji-cli Installation

### 3.1.1 Install Node.js and npm (if you haven't already)
Follow the instructions on the official website: [https://nodejs.org/](https://nodejs.org/)

### 3.1.2 Install gitmoji-cli globally:
```bash
npm install -g gitmoji-cli
````

## 3.2 gitmoji-cli Configuration and Usage

To configure gitmoji-cli, execute:

```bash
gitmoji -i
```

This will enable interactive mode for commits with emojis.

## 3.3 Configuration Example

To ensure all commits follow the standard:

```bash
gitmoji --config enable-emoji
```

## 3.4 Creating a Commit with gitmoji-cli

```bash
gitmoji -c
```

Choose the appropriate emoji, add the description, and finalize.

-----

# 4\. Endpoint Documentation Standard

Endpoint documentation must follow the Swagger standard, including:

  - Clear endpoint description.
  - Parameters and data types.
  - Request and response examples.
  - HTTP status codes.

-----

# 5\. Pull Request (PR) Standard

The PR title must follow the format:

```
(keyword): (requirement-id)/id(taskid)/short description
```

**Example:**

```
Feat: R1/id42/add report export functionality
```

The PR description **MUST** reference the associated task ID.
The PR description should desirably include:

  - Goal of the change.
  - Reference to related issues, if applicable.
  - If your task does not belong to a requirement type, just leave it out.

**Example:**

```
Feat: id42/add report export functionality
```

-----

# 6\. PR Review Rules

  - The PR must be reviewed by at least **one other developer** before being merged.
  - The code must follow the standards defined by the team.
  - Feedback must be clear and objective.

-----

# 7\. Task Creation Rules

  - The description and acceptance criteria must be clear and well-defined.
  - The task scope must be small enough to be completed within a sprint, ideally fragmented into small tasks for constant delivery and visible progress.
