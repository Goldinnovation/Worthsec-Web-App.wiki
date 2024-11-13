<div align="center">

### Welcome to the Git Code Commit System Guide

</div>

<div align="center">

#### This project uses the Atomic Commit Strategy

</div>

<br><br><br>

### What is an Atomic Git Commit?

An Atomic Git commit is a strategy that focuses on keeping each commit dedicated to a single, isolated change.

### Why is this important?

Whenever you create a feature, make an integration, or update a function or file, it's important to commit each change individually. This makes it easier to review, track, and roll back specific changes if necessary.

### How Does It Work?

Whenever you make a change or series of changes in the project, create a specific commit for each change. Follow these steps:

#### Step 1: Check Your Changes

Use `git status` to view your uncommitted changes:

![image](https://github.com/user-attachments/assets/2e2d224f-cb14-4a01-8786-900f99878cc1)

#### Step 2: Stage and Commit Your Changes

1. **Stage the Change**  
   Use `git add` to stage the file(s) related to your specific change.
   ```bash
   git add README.md

2. Create a commit which is related to the changes by following this steps: 

  ```bash
  git commit -m"Updated the README file by changing the Headline Project Setup and Contribution Guide to Project Setup and Contribution Guide - Backend"
   ```

3. Push the commit:
  ```bash
   git push 
   ```


---

</br>
</br>

### Example 2 - Creating a Second, Related Change

#### Step 1: check your changes:

Use `git status` to review the files you modified: 

![image](https://github.com/user-attachments/assets/bc28f57d-7688-443a-a41e-a788f66dfadd)

#### Step 2: Stage and Commit the Change: 

1. **Stage the Change**  
   Use `git add` to stage the file(s) related to your specific change.
   ```bash
   git add server/__tests__/Integration/
  ```

2. Create a commit which is related to the changes by following this steps: 
   ```bash
   git commit -m "Created the directory 'Integration' and a file called 'handleLogin.test.ts'. Started with creating an integration test for the login 
   function 'handleLogin'."
   ```

3. Push the commit:
  ```bash
   git push 
   ```








