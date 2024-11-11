The project uses the Vitest library for unit and integration testing.

The tree below represents the structure of the test directory:

```plaintext
│   └───__tests__   # Handles testing operations
│       ├───Integration
│       └───Unit
│           ├───Auth 
│           ├───Event  
│               └───Error 
│           └───User


```

Note:

Each function has an individual error-handling test, which is executed in the error directory.

---

The test starts with a describe method that outlines the overall functionality of the function. Inside the describe function are multiple tests that emphasize the desired inputs and outputs.
The execution of unit tests involves external factors, such as database queries; these processes are mocked using the vi.mock function from Vitest.
The mock function in Vitest creates simulated versions of responses, preventing direct interactions with external factors.

Example: 

```js



vi.mock("../../../libs/prisma", async () => {
  const actual = await vi.importActual<
    typeof import("../../../libs/__mocks__/prisma")
  >("../../../libs/__mocks__/prisma");
  // console.log(actual);
  return {
    ...actual,
    default: {
      userJoinEvent: {
        create: vi.fn().mockResolvedValue,
      },
    },
  };
});

describe("POST Method - Handles client requests to store an event and user ID in the userJoinEvent database table.", () => {
  it("should store the event ID selected by the user in the database and return a message.", async () => {
    const mockedprismaResponse = {
      user_id: "sdfsdfopsd",
      event_id: "sdsdfsd",
      createdAt: new Date(),
      joinId: "1", // Simulate generated ID
    };
    const mockRequest = getMockReq<AuthenticatedRequest>({
      user: {
        userId: "sdfsdfops",
      },
      body: {
        joinEventId: "kudssio",
      },
    });

    // Mock Response Data
    const { res: mockResponse } = getMockRes({
      status: vi.fn().mockReturnThis(),
      json: vi.fn(),
    });

    await prisma.userJoinEvent.create.mockResolvedValue(mockedprismaResponse); //mocked Prisma Client instance

    await userJoinEvent(mockRequest, mockResponse);

    expect(mockResponse.status).toHaveBeenCalledWith(200);
    expect(mockResponse.json).toHaveBeenCalledWith({
      message: "User has successfully join an event",
    });
  });
});





``