1. How can users exclude specific directories from secret scanning alerts on GitHub?

Through the repository's Settings tab, in the Code security and analysis menu.

By editing the repository's README.md file.

By configuring a secret_scanning.yml file, under the .github path in the repository.

Through the repository's Security tab, in the Secret scanning menu

Ans
1️⃣ Create the configuration file:

Location: .github/secret_scanning.yml
2️⃣ Define excluded directories in the file:

yaml
Copy
Edit
# .github/secret_scanning.yml
secret_scanning:
  exclusions:
    - "logs/"
    - "tests/secrets/"
    - "config/example.env"
3️⃣ Commit and push the changes to apply the exclusions.
