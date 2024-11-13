 <div align="center">

 ### Server Side Repository Structure
</div>

 <div align="center">

 #### The following tree represents the server-side structure and includes a brief description of each directory's role
</div>

--- 

```plaintext
├───server
│   ├───config             # Handles the configuration logic
│   ├───controller         # Handles the controller functions
│   │   ├───Auth
│   │   ├───Event
│   │   └───User
│   ├───lib                # Handles the mock libraries
│   │   └───__mocks__
│   ├───Middlware          # Handles the middleware logic
│   │   ├───Auth
│   │   └───User
│   ├───prisma             # Contains the ORM schema and migration history
│   │   └───migrations
│   │       ├───20230928140005_init
│   │       ├───20230928140316_init
│   ├───router             # Handles the API endpoints
│   │   ├───Auth
│   │   ├───Event
│   │   └───User
│   └───__tests__          # Handles testing operations
│       ├───Integration
│       └───Unit
│           ├───Auth 
│           ├───Event
│           │   └───Error
│           └───User
         
   


```