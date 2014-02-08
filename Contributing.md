## Contributing to the project

### Preparing before pushing

**For Unix/Linux Developers**

Please, before pushing, use the following commands:

```bash
# change access flags
find . -type f -exec chmod 0644 {} \;

# convert files to Unix format (CRLF to LF)
find . -type f -exec dos2unix {} \;
```

or add it to your [git hooks](http://git-scm.com/book/en/Customizing-Git-Git-Hooks)

**For Windows Developers**

- Turn on saving files to Unix format in your IDE/editor, or сustomize your git so change the line endings when pushing to LF.
- Customize your git so that he doesn't changed the access rights when it pulling/cloning the code

For more information, and to find other solutions see [git-config(1) Manual Page](https://www.kernel.org/pub/software/scm/git/docs/git-config.html)

### The commit type

**The first word in the commit message gives the commit type:**

- If the commit is about a fix, the commit message must begin with the keyword 'Fixed issue'
- If the commit is about a change in LS feature, the commit message must begin with the keyword 'Updated feature'
- If the commit is about a change in a translation, the commit message must begin with the keyword 'Updated translation'
- If the commit is about a new feature, the commit message must begin with the keyword 'New feature'
- If the commit is about a new translation, the commit message must begin with the keyword 'New translation' 

Use `Fixed issue #2565:` where ever possible if an issue is opened in github.

Examples:
```sh
git commit -m "Fixed issue #2565: short issue description"
git commit -m "Updated feature: short feature description"
git commit -m "Updated translation: short description"
git commit -m "New translation: short description"
git commit -m "New feature: short feature description"
```

Use one line only short meaningful description for logs not more than 72 chars. And if that makes sense, describe what changed and explain why it changed. Use for this purpose description field.

Example:
```sh
$git commit
```
```
Fixed issue #2565: short issue description

Long issue description. Describe what changed and explain why it changed
```

Follow the Subject with a blank line. 
