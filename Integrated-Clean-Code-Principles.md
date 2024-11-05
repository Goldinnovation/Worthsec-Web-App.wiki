



Example of a not cleaned Code: 

Code smells: 
- does not follow consistent naming conventions below uses snake_case rather than camelcase 
- uses try, catch block wrong 
- has dead codes in the function 
- Early Returns prevent further execution
- bad Error identification and messages
- includes Polymorphism 


```js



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


async function userJoinEvent(req: AuthenticatedRequest, res: Response): Promise<void> {
    try {

        const userId = req.user.userId
        const eventId = req.body.joinEventId

        if (!userId) {
            res.status(400).json({ message: 'Invalid Request, userId is required' });
            return;
        }

        if (!eventId) {
            res.status(400).json({ message: 'Invalid Request, eventId is required' });
            return;
        }


        await prisma.userJoinEvent.create({
            data:
            {
                user_id: userId,
                event_id: eventId
            }
        })

        res.status(200).json({ message: "user successfully Join a event" })



    } catch (error) {
        console.error('Unexpected server-side error in userJoinEvent function:', error)
        res.status(500).json({ message: "Unexpected Error on the server side", error })

    }

}


```
