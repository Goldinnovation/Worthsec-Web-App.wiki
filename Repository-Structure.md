 <div align="center">

 ### Server Side Repository Structure
</div>


#### The following tree represents the server-side structure and includes a brief description of each directory's role
--- 

```plaintext
├───server
│   ├───config #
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