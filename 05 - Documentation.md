# Documentation Prompts

## Generating Docs
```
I need to create documentation for [project/component name]. Please generate:

1. An overview of the [project/component]
2. Installation instructions
3. Configuration options
4. API reference (if applicable)
5. Usage examples
6. Troubleshooting guide
7. FAQ section

For each section, consider:
- The target audience (e.g., developers, end-users)
- Any prerequisites or dependencies
- Common pitfalls or misconceptions
- Best practices

Please use clear, concise language and include relevant code snippets where appropriate.
```


#### Refining for accuracy, things to note

* **Review for accuracy:** Go through the docs and ensure all information aligns with your actual code and intended functionality.
* **Check for clarity:** Make sure explanations are clear and understandable to your target audience.
* **Verify code snippets:** Test any included code examples to ensure they work as expected.
* **Add project-specific details:** Incorporate any unique aspects of your project that the AI might not be aware of.
* **Enhance with visuals:** Consider where diagrams, flowcharts, or screenshots could enhance understanding.



## Refining Specific Sections
```
Please review and improve the following documentation section:
[Paste section here]

Consider:
1. Clarity of explanation
2. Completeness of information
3. Appropriate level of detail for the target audience
4. Consistency with best practices in technical writing
Suggest improvements and explain your reasoning.
```



## API Docs
```
Generate API documentation for the following endpoint:
[Paste endpoint details]
Include:
1. Endpoint URL and method
2. Request parameters and their types
3. Request body format (if applicable)
4. Response format and possible status codes
5. Example request and response
6. Any authentication requirements
7. Rate limiting information (if applicable)
```


## README file
```
Create a README.md file for my GitHub repository. The project is [brief description]. Include:
1. Project title and description
2. Installation instructions
3. Usage examples
4. Contributing guidelines
5. License information
6. Badges (e.g., build status, version, etc.)
Use proper Markdown formatting and consider adding a table of contents for easier navigation.
```


## User Guides
```
Generate a user guide for [product/feature name]. The target audience is [describe audience]. Include:
1. Introduction and purpose of the product/feature
2. Getting started guide
3. Main features and how to use them
4. Advanced usage tips
5. Troubleshooting common issues
Use simple language and consider including step-by-step instructions with hypothetical screenshots placeholders.
```


## Code Comments & Docstrings
```
Generate appropriate comments and docstrings for the following code:
[Paste code here]
Follow [language-specific] conventions for docstrings. Include:
1. Brief description of the function/class
2. Parameters and their types
3. Return value and type
4. Any exceptions that might be raised
5. Usage examples if the function/class usage is not immediately obvious
```



## Living Docs

* **Version your documentation:** Keep your docs in version control alongside your code.
* **Update docs with code changes:** Whenever you make significant code changes, use this prompt
```
I've made the following changes to my code:
[Summarize changes]
Please update the relevant sections of the documentation to reflect these changes. 
Highlight any breaking changes or new features that users should be aware of.
```
* **Periodic review:** Every few weeks or months, depending on your project pace, use this prompt
```
Please review the following documentation:
[Paste current docs]
Considering the latest best practices and common user pain points in similar projects:
1. Suggest any sections that should be added or expanded
2. Identify any parts that might be outdated or no longer relevant
3. Recommend improvements for clarity and user-friendliness
```




#### Caution:

* **Project-specific knowledge:** AI can’t know the unique contexts or decisions behind your specific project. Make sure to inject this personal knowledge into your docs.
* **User empathy:** While AI can write clear instructions, you know your users best. Always review the docs from your users’ perspective.
* **Branding and voice:** If your project or company has a specific tone or style guide, you’ll need to adjust the AI-generated content accordingly.
* **Sensitive information:** Be careful not to include any sensitive or proprietary information in your prompts to the AI.
