# Testing with Vitest

The project uses the **Vitest** library for both unit and integration testing.

## Test Directory Structure

The following tree represents the structure of the test directory:

```plaintext
│   └───__tests__          # Handles testing operations
│       ├───Integration    # Contains integration tests
│       └───Unit           # Contains unit tests
│           ├───Auth      # Tests related to authentication
│           ├───Event     # Tests related to events
│           │   └───Error # Tests related to event error handling
│           └───User      # Tests related to user functionality


```

Note:

Each function has an individual error-handling test, which is placed in the Error directory under the corresponding module.

---

</br></br></br>

# Test Structure and Execution

The tests start with a describe block that outlines the overall functionality of the function being tested. Inside the describe block, multiple individual tests are defined to verify the desired inputs and outputs of the function.

Since unit tests often involve external factors (such as database queries), these interactions are mocked using Vitest's vi.mock function. The mock function simulates external responses, preventing direct interactions with real external systems during the tests.

# Example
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