 <div align="center">

 ### Welcome to the Git Code Comment System Guide page.
</div>


 <div align="center">

 #### This guide introduces you to the code commit strategy of this project. 
</div>

---

#### This project uses the Atomic Commit strategy

</br>

### What is an Atomic git commit?

</br>

Atomic Git commit is a commit strategy that focuses on a single action. 

### What does that mean? 
</br>
when ever you create a feature or integration, please commit!
When ever you update a function or file, please commit!


### How does it work? 

Whenever you do a change or multiple changes in the project, do a specified commit on the change. 

1. Use the command git status to see your changes: 

![image](https://github.com/user-attachments/assets/2e2d224f-cb14-4a01-8786-900f99878cc1)


2. Create a commit which is related to the changes by following this steps: 
 
  2.1 Use git add on the specified change
  ```bash
   git add README.md 
   ```


  2.2 Describe the changes on the commit
  ```bash
  git commit -m"Updated the README file by changing the Headline Project Setup and Contribution Guide to Project Setup and Contribution Guide - Backend"
   ```

  2.3 Push the commit:
  ```bash
   git push 
   ```


---

Example 2 - Related to the second change: 

1. Use the command git status to see your changes:
![image](https://github.com/user-attachments/assets/bc28f57d-7688-443a-a41e-a788f66dfadd)

2. Create a commit which is related to the changes by following the steps: 
 
  2.1 Use git add on the specified change
   ```bash
   git add server/__tests__/Integration/
   ```

 
  2.2 Describe the changes on the commit
   ```bash
   git commit -m "Created the directory 'Integration' and a file called 'handleLogin.test.ts'. Started with creating an integration test for the login 
   function 'handleLogin'."
   ```


  2.3 Push the commit
   ```bash
   git push 
   ```









