# Experiment 1 — Git Version Control for ML Projects

## Aim
To create a structured Machine Learning project repository using Git and understand branching, committing, merging and collaboration workflows.

## Tools Required
- Git 2.54.0
- GitHub
- Python 3

## Project Structure
```text
01_Git_ML_Project/
├── data/
├── notebooks/
├── src/
│   ├── preprocessing.py
│   └── train.py
├── models/
├── tests/
├── config/
├── docs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Procedure
1. Verified Git installation and configured Git identity.
2. Created the project directory and initialized Git.
3. Created the standard ML project structure.
4. Staged files and created the initial commit.
5. Created a GitHub repository and connected the local repository.
6. Pushed the project to GitHub.
7. Created `feature-data-preprocessing`, added `preprocessing.py`, committed and merged it into main.
8. Created `feature-model-training`, added `train.py`, committed and merged it into main.
9. Pushed all changes to GitHub and verified commit history.

## Activity
Created the `feature-model-training` branch, added `src/train.py`, committed the changes and merged the branch into main.

## Results
- Git version: 2.54.0
- Initial commit: `ac91a25`
- Preprocessing commit: `68d0b2c`
- Model training commit: `b83bdb2`
- GitHub push: Successful
- Final Git status: Working tree clean

## Conclusion
Successfully implemented Git version control for a structured ML project, including repository initialization, branching, committing, merging and GitHub collaboration.
