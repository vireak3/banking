# Installing Maven on Mac

- **Created:** 2026-05-25 08:36:06 UTC
- **Updated:** 2026-05-25 08:36:22 UTC
- **Messages:** 4

---

### You

install maven on mac

### Claude

Here's how to install Maven on macOS:

**Using Homebrew (recommended):**

```bash
brew install maven
```

Verify with:

```bash
mvn -version
```

**Manual install (if you don't use Homebrew):**

1. Download the binary archive from https://maven.apache.org/download.cgi
2. Extract it somewhere like `~/apache-maven-3.9.x`
3. Add to your shell profile (`~/.zshrc` or `~/.bash_profile`):

```bash
export M2_HOME=~/apache-maven-3.9.x
export PATH=$M2_HOME/bin:$PATH
```

4. Reload: `source ~/.zshrc`

Make sure you have Java (JDK 17+) installed first — Maven requires it. You can check with `java -version`.

### You

install brew

### Claude

Run this in Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

It'll ask for your password and guide you through the process. After it finishes, it may tell you to add Homebrew to your PATH — follow those instructions (usually something like adding `eval "$(/opt/homebrew/bin/brew shellenv)"` to your `~/.zshrc`), then restart Terminal or run `source ~/.zshrc`.
