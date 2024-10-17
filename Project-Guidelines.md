# Guidelines

## PR Template
The PR should follow this structure :
```
## Title
### Description
This PR introduces... It closes issue #...
### Changes
### Files 
#### Added
- file 1
- file 2
- ...
#### Modified
#### Removed
### Dependencies Added
- dependency 1 for XXX
- ...
### Testing
### Screenshots (if applicable)
```

## Code Review Template
Make sure Code Reviews follow this structure :
```
### Summary
### Important (which includes)
#### Code Quality
[This includes readability, consistency]
#### Functionality
[This includes correctness, edge cases]
#### Performance (if applicable)
#### Security (if applicable)
### Testing
### Documentation
### Suggestions
### Steps before merge
[Explicit the changes you want the assignee to implement before you approve this PR]
```

## Code Review
- Major issues / improvements / minor issues
- Ask questions when code is unclear
- Prefix commentaries with tag, consistently if done : `Important` or `Nitpick` or `Question`
- Constructive criticism. "LGMT" (Looks good to me!)
- In **ENGLISH**

## Communication Protocol
* Notify the group about the problem
* Meet up in person: create issue (@Coaches), create **BRANCH**
* Do other tasks while concerned classes are fixed
* Assign responsibilities to solve the problem (Scrum Master)
* Notify the group when fixed
* (If someone is absent, ask for clean PR)

## PO Backlog maintenance

The PB should contain : 

* Epics as items with two tags: one user story tag (Epics) and one ID tag (Epic)
   * We apply the ID tag to the corresponding tasks and user stories
* All user stories that are not completely implemented

When a user story in the PB is implemented, we place it in the corresponding "Done" section.
At the beginning of each sprint, the PO creates tasks corresponding to the user stories/epics he wants to implement.

## Branches Naming Conventions
### Format
`<type>/<epic>/<description>`  
All **lowercase**, use **slashes** (/) to indicate folders and **hyphens** (-) to separate words. For instance, `feat/authentication/view-model`  
### Types
* “feat”: used for developing new features
* “fix”: used to fix bugs
* “release”: used to prepare for a new production release
* “docs”: used to write, update or fix documentation
* more if needed, following the [Conventional Commits](https://kapeli.com/cheat_sheets/Conventional_Commits.docset/Contents/Resources/Documents/index) type naming convention if applicable (for consistency and ease of use)
### Epics
Use epics as defined in the scrum board.
### Description
The name should be descriptive and concise.

## Stand-Up Meetings
Place: **BC rooms**
* Mondays 10:15 - 10:30
* Wednesdays 10:15 - 10:30 
* Fridays 9:15 - 10:00  
Link for Stand-Up meetings minutes [here](https://docs.google.com/spreadsheets/d/1ryZ54y1u627vp-O4bDl9NmQyQ_2KB46hSIKxkmJLXak/edit?usp=sharing)  
Link for Team Retrospective [here](https://docs.google.com/spreadsheets/d/1szdKf93JoV6y9aaq7qLUYfcqH4AR1bJ-9bVVUFvrmBE/edit?usp=drive_link)

## SM and PO Timetable
| Date            | Milestone / Week / Sprint | Scrum Master | Product Owner |
|-----------------|---------------------------|--------------|---------------|
| 7 Oct - 13 Oct  | M1 / W5 / S1              | Alejandra    | Bruno         |
| 14 Oct - 20 Oct | M1 / W6 / S2              | Charlie      | Laura         |
| 21 Oct - 27 Oct | Vacation                  | Alonso       | Harrishan     |
| 28 Oct - 3 Nov  | M1 / W7 / S3              | Laura        | France        |
| 4 Nov - 10 Nov  | M2 / W8 / S4              | Bruno        | Alonso        |
| 11 Nov - 17 Nov | M2 / W9 / S5              | France       | Alejandra     |
| 18 Nov - 24 Nov | M2 / W10 / S6             | Alonso       | Charlie       |
| 25 Nov - 1 Dec  | M3 / W11 / S7             | Bruno        | Laura         |
| 2 Dec - 8 Dec   | M3 / W12 / S8             | Harrishan    | Alonso        |
| 9 Dec - 15 Dec  | M4 / W13 / S9             | Alejandra    | France        |
| 16 Dec - 22 Dec | M4 / W14 / S10            | Charlie      | Harrishan     |

