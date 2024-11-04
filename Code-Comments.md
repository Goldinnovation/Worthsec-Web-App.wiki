
 The following paragraph provides a short introduction to how this project handles code comments.
</br>
</br>



This project uses two different types of comments: the first is a simple documentation description, and the second is a JSDoc documentation comment.

### Documentation description comment

The documentation description comment provides a simple, single-line explanation about the algorithm. This approach is mostly used when we want to explain the logic of a function.

Example: 

```js
/** This function queries the interests of the current user's friends and compares them with the current user's interests to add new, unique interests to the current user's interest data list  */
export const handlesuserFriendsInterest = (currentUserFriends: any | undefined, req: AuthenticatedRequest, res: Response) => { 

...
}
```

### JSDoc documentation

The JSDoc documentation comment type provides more detailed explanations about a function. It includes information such as the purpose of the function, details about the arguments passed to the function, and the return values. These comments are placed at the top of each module function.

Note: Currently, this project primarily uses module functions to handle server logic, but this might change in the future.Exmaple: 

```js
/**
 * Purpose Statement--userFavourEvent
 * The function allows the current user to favour an Event. 
 * Furthermore it gives the user the ability to store and retrieve the data for a period of time.



/**
 * Function Signature--userFavourEvent
 * 
 * @param {string} currentUserId - The value represents the ID of the current user that favoured the Event.
 * @param {string} favour_event_Id - The value represents the ID of the Event that was favoured by the user.
 * @returns {string} Returns a statement that the user was successfully stored in the userFavourEvent table.
 */


export async function userFavourEvent(req: AuthenticatedRequest, res: Response): Promise<void> {
....
}



```


