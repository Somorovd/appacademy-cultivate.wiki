This project took up a lot more time than I expected, but I learned a lot about sequelize queries and handling endpoints. 

I saw other people were querying each table separately, but I wanted to try and minimize the number of queries I did so I had a lot of includes. Here is an example on the request attendance to an event endpoint, POST /api/events/:eventId/attendance. 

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