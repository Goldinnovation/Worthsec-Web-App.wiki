 <div align="center">

 ### Server Side Repository Structure
</div>

 <div align="center">

 #### The following tree represents the server-side structure and includes a brief description of each directory's role
</div>

--- 

```plaintext
├───server
│   ├───__tests__ 
│   │   ├───Integration 
│   │   └───Unit
│   ├───config  # Handles the configuration logic
│   ├───controller
│   │   ├───Auth
│   │   ├───Event
│   │   └───User
│   ├───libs
│   │   └───__mocks__
│   ├───Middlware
│   │   ├───Auth
│   │   └───User
│   ├───prisma
│   │   └───migrations
│   │       ├───20230928140005_init
│   │       ├───20230928140316_init ...
│   ├───router
│   │   ├───Auth
│   │   ├───Event
│   │   └───User
│   ├───utils
│   └───__tests__
│       ├───Integration
│       └───unit

```