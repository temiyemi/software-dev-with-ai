# Version Control and Collaboration Prompts

## AI-Generated Commit Messages
```
I've made the following changes to my code:
[Paste your git diff or describe the changes]

Please help me create a commit message that:
1. Summarizes the changes concisely (50 characters or less for the subject line)
2. Provides more details in the body (wrap at 72 characters)
3. Follows best practices for git commit messages
4. Includes any relevant issue numbers or references

The commit message should be informative enough that team members can understand the changes without having to look at the code.
```

## Resolving Merge Conflicts 
```
I'm facing the following merge conflict:
[Paste the conflicting code sections]

The feature I'm trying to merge aims to: [Briefly describe the feature's purpose]

Please help me resolve this conflict by:
1. Analyzing both versions of the code
2. Suggesting the best way to combine the changes
3. Providing a resolved version of the code
4. Explaining the reasoning behind the suggested resolution

Also, please advise if there are any potential issues or side effects I should be aware of after this merge.
```

## Enhancing Pull Request Reviews
```
Please review the following pull request:
[Paste the PR diff or provide a summary of changes]

In your review, please:
1. Identify any potential issues or improvements in the code
2. Check for adherence to our project's coding standards and best practices
3. Suggest any tests that might be needed
4. Point out any parts of the code that might need more documentation
5. Highlight any security or performance concerns

For each point, provide a brief explanation and, if applicable, suggest how it could be addressed.
```

## Prompt Ideas for Version Control and Collaboration Tasks

### - For creating a .gitignore file
```
I'm starting a new [language/framework] project. Please help me create a comprehensive .gitignore file that:
1. Excludes common system and IDE files
2. Ignores language-specific build artifacts and dependencies
3. Ensures no sensitive information (like API keys) is accidentally committed

Please provide explanations for any non-obvious entries.
```

### - For writing release notes
```
We're preparing to release version [X.Y.Z] of our software. Based on the following commit history since our last release:
[Paste relevant commit history]

Please help me draft release notes that:
1. Summarize key new features
2. List any breaking changes and migration steps
3. Mention bug fixes and performance improvements
4. Thank contributors (if applicable)

The tone should be professional but friendly, suitable for both technical and non-technical readers.
```

### - For improving branch naming conventions
```
Our team needs a consistent branch naming convention. Please suggest a branch naming strategy that:
1. Clearly indicates the type of work (e.g., feature, bugfix, hotfix)
2. Includes relevant ticket or issue numbers
3. Is concise but descriptive

Provide examples for different scenarios and explain the rationale behind the suggested convention.
```

#### Caution:

* **Team Dynamics:** AI can suggest best practices, but understanding and adapting to your team’s unique dynamics requires human insight.
* **Project Context:** While AI can analyze code changes, humans are better at understanding the broader context of why certain changes are being made.
* **Conflict Resolution:** AI can suggest resolutions to merge conflicts, but sometimes resolving conflicts requires discussion and compromise among team members.
* **Code Ownership:** AI can help with reviews, but decisions about code ownership and architecture often require human discussion and agreement.
* **Continuous Improvement:** Use AI’s suggestions as a starting point for ongoing discussions about how to improve your team’s processes.

