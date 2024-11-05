

Example of a not cleaned Code: 
```js

code smells: 

  async function  userJoinEvent (req: AuthenticatedRequest, res: Response): Promise<void> {

    const joined_user_id = req.user.userId
    const joined_event_id = req.body.joinEventId

    // console.log(joined_event_id);
    // console.log(joined_user_id);

    try {
        if (joined_user_id && joined_event_id ) {

            const joinusertoEvent = await prisma.userJoinEvent.create({
                data:
                {
                    user_id: joined_user_id,
                    event_id: joined_event_id
                }
            })

            // console.log(joinusertoEvent)
            res.status(200).json({ message: "user successfully Join a event" })
        }else{
            res.status(400).json({message: "Invalid Request on userJoinEvent handler function"})
        }

    } catch (error) {
        console.log('Error on server side:', error)
        res.status(500).json({ message: "Unexpected Error on serverside" })

    }

}

```

```js


  async function  userJoinEvent (req: AuthenticatedRequest, res: Response): Promise<void> {
    try {

    const joinedUserId = req.user.userId
    const joinedEventId = req.body.joinEventId

    if(!joinedUserId) {
        res.status(400).json({ message: 'Invalid Request, joined_user_id on  handler function userJoinEvent does not exist' });
    }

    if(!joinedEventId) {
        res.status(400).json({ message: 'Invalid Request, joined_event_id on  handler function userJoinEvent does not exist' });
      }


    const getUserJoinedEvents = async() => {

            const joinusertoEvent = await prisma.userJoinEvent.create({
                data:
                {
                    user_id: joinedUserId,
                    event_id: joinedEventId
                }
            })
            res.status(200).json({ message: "user successfully Join a event" })
    }

        await getUserJoinedEvents()
           

    } catch (error) {
        console.log('Unexpected server side Error on userJoinEvent function:', error)
        res.status(500).json({ message: "Unexpected Error on serverside", error })

    }

}




```
