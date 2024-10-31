### Server Side Repository Structure
```plaintext
├───server
│   ├───config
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
├───Service
│   └───Explore
├───styles
│   ├───exploreStyle
│   ├───searchStyle
│   └───sliderStyle
├───SVG
└───utils
    ├───connectUtils
    ├───header
    ├───homeUtils
    ├───notification
    ├───searchutils
    ├───sliderutils
    ├───userFeed
    └───userfriendsutils
```