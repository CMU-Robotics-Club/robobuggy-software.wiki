Welcome to the RoboBuggy Software Wiki!

This should contain **all** the necessary documentation about RoboBuggy Software, including design decisions, weird extraneous features, and overall important information about what is happening

# Format
- Add a new page for every significant component of the software stack.
- Use descriptive headings and subheadings.
- Generously use links to and from the Wiki pages. (Relevant) references make everything easier to understand.

# Best Practices
Each pull request to main must include a linked point to the Github Wiki where information was added about what the changes were created, relevant bugs, and how each of these will be tackled. The goal is to have this wiki keep up to date with the code, and no changes should be PR'd without any relevant information here.


# Software Team Productivity Workflow

- **Weekly Meeting (pre-rolls, typically Wednesday)**
    - Plan tentative goals for the upcoming week.
    - Assign mock roll tasks and decide which features should be prioritized for testing.
    - Finalize the codebase that will run on the buggy during the weekend’s rolls.
        
- **Rolls**
    - Test features live on the buggy.
    - Record results, note any failures, and make live fixes if necessary (pushed to `rolls` branch by EOD on Sat and Sun).
    - Collect data, logs, and observations for debugging and future development.
        
- **Standup (post-rolls, typically Monday)**
    - Debrief the results of the weekend’s rolls (what worked, what didn’t, what broke).
    - Perform the 2PR merge from `rolls` into `main` for successfully tested changes.
    - Ensure documentation is updated to reflect what was learned.
    - Re-scope or pivot feature plans for the next round of mock rolls based on outcomes.

- **Mock Rolls (typically Tuesday)**
    - Used for quick validation and experimentation.
    - Any code is allowed to run, without the same review requirements as full rolls.
    - Provides early feedback on features before committing them to weekend testing.


# Robobuggy Guide to Git Gud

## 2PR 

Our workflow follows a **2PR process**, which stands for both _two people reviewing_ and _two pull requests_. Every feature branch is merged into `rolls` first, and then after successful tests during rolls from `rolls` into `main`. The merge into `rolls` always requires at least one approval from a software lead or shoulder and one approval from any software member. The second PR (`rolls` → `main`) is typically done in person during standup to keep everyone aligned, and formally requires two approvals from a software lead and another lead or shoulder, and two more approvals from any software members present.

**Software Leads**: Saransh, Rishi  
**Software Shoulders**: Mehul, Tia



## Development Workflow

1. Work on individual feature branches
    - Should be branched off the latest commit from `main`.
    - If `main` is ahead of a feature branch, rebase on `main` before PR'ing changes. 
    - Mock rolls can be done with any code.
        
2. PR into `rolls` (squash+merge)    
    - Emphasis on code style, functional review, etc.
    - Requires at least one software lead/shoulder approval and one approval from any software member.
    - Generally done offline throughout the week.
    - Long-lived feature branches must include latest changes from `main`.
    - Short-lived feature branches are archived.
        
3. Rolls done with `rolls` branch
    - Changes _may_ be done live, but must be committed on the buggy and pushed to GitHub by EOD under 2PR.
        - This is one of the two scenarios where commits can be directly pushed to `rolls`.)
        
4. 2PR merge into `main` (squash+merge)
    - Typically done on Mondays during software standup.
    - Requires one approval from a software lead **and** a second approval from another software lead/shoulder, plus two more from any software members (if present).
    - Emphasis on documentation—explain what happened during rolls, impacts on the codebase, etc.
        - These descriptions should be long-lasting.    
    - Verify that all changes were tested (and worked) during rolls.
    - Small fixes identified during this PR _may_ be committed to `rolls` before merging into `main`.
        - This is the other of the two scenarios where commits can be directly pushed to `rolls`.)
    - Keep `rolls` branch.
        
5. Merge changes from `main` into other active feature branches (through rebase).
