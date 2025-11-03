## 🧱 Commit Message Style

We follow the **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)** convention, enhanced with **[Gitmoji](https://gitmoji.dev/)** to make commit history expressive, readable, and standardized.

### 🧩 Structure

```
[EMOJI] [TYPE](optional scope): [concise description]
```

#### ✅ Example:

```
✨ feat(auth): add Google OAuth integration
```

### 🧠 Guidelines

1. **1 action = 1 commit** — atomic commits are easier to track.
2. **Use present tense and imperative mood:**

    * ✅ “add feature”, ❌ “added feature”.
3. **Limit the first line to 72 characters.**
4. **Reference issues or PRs in the footer:**

   ```
   Closes #42
   ```
5. **NEVER** use text emoji codes like `:sparkles:` — **ALWAYS** use real emojis like `✨`.
6. **Follow Conventional Commit prefixes:**
   `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `release`.

---

### ✨ Examples

| Example                                                               | Description                      |
|-----------------------------------------------------------------------|----------------------------------|
| ✨ `feat(workers): update environment variables`                       | Add new environment variables    |
| ⚡️ `feat(components/Hash): performance improvement in hashes`         | Optimize hashing function        |
| 🐋 `chore(Dockerfile): dockerize the project`                         | Add Dockerfile and configuration |
| 🌱 `feat(seeds/users.js): add seeders for the User entity`            | Add seeders for users            |
| ♻️ `refactor(App/index.js): change CamelCase variables to snake_case` | Code refactor                    |
| 🚨 `style(App): correct eslint errors`                                | Fix linting issues               |
| 🚧 `feat(models/index.js): progress in the development of models`     | Work in progress                 |
| 👮 `chore(auth0): connect project with auth0 for login`               | Integrate auth0                  |
| 🚚 `refactor(config.js): move config.js to config/index.js`           | File relocation                  |
| 🌳 `env(template.env): make .env file as a guide without secrets`     | Add environment example file     |

---

### 🧩 Common Commit Types

| Type          | Meaning                             | Example                           |
|---------------|-------------------------------------|-----------------------------------|
| **feat:**     | Add a new feature                   | `feat: add Discord OAuth support` |
| **fix:**      | Fix a bug                           | `fix: handle invalid OAuth token` |
| **docs:**     | Documentation changes only          | `docs: update README`             |
| **style:**    | Code style changes (no logic)       | `style: format code`              |
| **refactor:** | Code change without behavior change | `refactor: simplify auth logic`   |
| **perf:**     | Performance improvements            | `perf: optimize loading`          |
| **test:**     | Add or modify tests                 | `test: add auth middleware tests` |
| **chore:**    | Routine or tooling changes          | `chore: update dependencies`      |
| **release:**  | Version bump                        | `release: v0.1.2`                 |

---

### 🚀 Gitmoji Reference

| Emoji                         | Type     | Use Case                          |
|-------------------------------|----------|-----------------------------------|
| ✨ `:sparkles:`                | feat     | New feature                       |
| 🔖 `:bookmark:`               | chore    | Release or version tag            |
| 🚧 `:construction:`           | feat     | Work in progress                  |
| 🧱 `:bricks:`                 | feat     | Infrastructure changes            |
| 🏗️ `:building_construction:` | refactor | Architectural changes             |
| ♻️ `:recycle:`                | refactor | Code refactoring                  |
| 🎨 `:art:`                    | style    | Improve structure or format       |
| 🐛 `:bug:`                    | fix      | Bug fix                           |
| 🚑️ `:ambulance:`             | fix      | Critical hotfix                   |
| 🔒️ `:lock:`                  | fix      | Security issue                    |
| 🐋 `:whale:`                  | chore    | Docker-related changes            |
| 📦️ `:package:`               | chore    | Package changes                   |
| 💚 `:green_heart:`            | chore    | CI/CD related                     |
| 🚀 `:rocket:`                 | chore    | Deployment                        |
| ⚡️ `:zap:`                    | feat     | Performance improvement           |
| 🚨 `:rotating_light:`         | style    | Fix compiler or linter warnings   |
| 🌱 `:seedling:`               | feat     | Add seeds                         |
| 🚚 `:truck:`                  | refactor | Move or rename files              |
| 🍱 `:bento:`                  | feat     | Add assets                        |
| 💩 `:poop:`                   | refactor | Poorly written code / FIXME       |
| 🔧 `:wrench:`                 | feat     | Configuration file changes        |
| 🌳 `:deciduous_tree:`         | env      | Environment variables / .env      |
| 📱 `:iphone:`                 | refactor | Responsive/mobile-related changes |
| 👮 `:cop:`                    | chore    | Security or permissions           |
| 📝 `:memo:`                   | docs     | Documentation                     |
| ✅ `:white_check_mark:`        | test     | Add successful tests              |

> 🧭 You can find a full gitmoji list at [gitmoji.dev](https://gitmoji.dev).

---

### 💡 Contribution Flow

Contributions make the open source community an amazing place to learn, inspire, and create.
Any contributions you make are greatly appreciated 💜

```bash
# 1. Fork the repository
# 2. Clone your fork
git clone https://github.com/<USERNAME>/<REPO>.git

# 3. Create a feature branch
git checkout -b feat-something-amazing

# 4. Stage your changes
git add .

# 5. Commit with Conventional Commit + Gitmoji
git commit -m "✨ feat(auth): add Discord login support"

# 6. Push and create a Pull Request
git push origin feat-something-amazing
```