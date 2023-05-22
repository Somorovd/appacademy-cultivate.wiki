This project took up a lot more time than I expected, but I learned a lot about sequelize queries and handling endpoints. 

I saw other people were querying each table separately, but I wanted to try and minimize the number of queries I did so I had a lot of includes. Here is an example on the request attendance to an event endpoint, POST /api/events/:eventId/attendance. 

First I get the Events table. If I cant find anything I know the event doesnt exists so I could send back a 404. I include the Groups table so that I can access the Memberships join table by including Users. I need to cross-reference the current user to the members of the group associated to the event. I also include the Users table from Events to access the Attendances join table to make sure that the current user is not already attending or has not already made a request.  

```js
const event = await Event.findByPk(eventId, {
  attributes: ["id"],
  include: [
    {
      model: Group, attributes: ["id"],
      include: {
        model: User, as: "Members",
	attributes: ["id"],
        through: {
	  attributes: ["status"],
	  where: { "status": { [Op.ne]: "pending" } }
	},
        required: false,
	where: { "id": userId }
      }
    },
    {
      model: User, attributes: ["id"],
      through: { attributes: ["status"] },
      where: { "id": userId },
      required: false
    }
  ]
});
```

These queries were getting very long and ugly so I wanted to simplify them and hide the ugliness somewhere else not in the route handlers. To solve this I created a bunch of scopes on the model files to perform the repeated queries. Here is a scope on the Groups model that includes all the information I would need to check the authorization of the current user: the organizer id of the group and the membership status of the current user to the group. 

```js
scopes: {
      includeAuthorization(userId) {
        const { User } = require("../models");
        return {
          attributes: ["organizerId"],
          include: [{
            model: User, as: "Members", attributes: ["id"],
            through: { attributes: ["status"], where: { "status": "co-host" } },
            required: false,
            where: { "id": userId }
          }]
        }
      },
}
```

Then I can use it like this, the code is much cleaner and having a name means you dont have to spend a long time trying to understand what the query is doing. 

```js
const group = await Group.scope([
  { method: ["includeAuthorization", userId] }
]).findByPk(groupId);
```

I then went one step further and reduced a number of my queries to a few keys in an 'options' object that would turn on or off the scopes that I wanted. Long queries could now be written like this one where I want to get the venues for a certain group if the user is authorized. 

```js
const options = { groupIds: groupId, auth: userId, venues: true }
const group = (await getGroupsInfo(options))[0];
```

I was not able to break all the queries down this far, but it was an interesting exercise for the ones I could. 