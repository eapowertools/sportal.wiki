When it comes to managing the users shown in Sportal, you have the ability to add from a 'preset' list of users (great for demoing), or adding your own custom user (great for testing). You start by clicking the `Add user` button, which will open the `New user` dialog screen.
![New user](imgs/newUser.png)

On this page, you can add one of the default personas (listed below), or your own user.  
**Personas:**

```
[
    {
        "name": "Emily Tiernen",
        "email": "emily.tiernen@saaspersonas.dev",
        "groups": ["Executive", "North", "South"]
    },
    {
        "name": "Landon Bozak",
        "email": "landon.bozak@saaspersonas.dev",
        "groups": ["Sales", "North", "South", "Marketing"]
    },
    {
        "name": "Claire Palmer",
        "email": "claire.palmer@saaspersonas.dev",
        "groups": ["Sales", "South", "Marketing"]
    },
    {
        "name": "Ryan Caruso",
        "email": "ryan.caruso@saaspersonas.dev",
        "groups": ["Supply Chain"]
    },
    {
        "name": "Jonathan Sway",
        "email": "jonathan.sway@saaspersonas.dev",
        "groups": ["Qlik Developer", "IT"]
    },
    {
        "name": "Jerry Bly",
        "email": "jerry.bly@saaspersonas.dev",
        "groups": ["External"]
    },
    {
        "name": "Ted Graff",
        "email": "ted.graff@saaspersonas.dev",
        "groups": ["Qlik Developer", "IT"]
    }
]
```

If you are adding your own user, you must enter a name and email. The `Subject` will be auto-generated. **If** the subject starts with `sportal`, you will also have the ability to delete this user at a later date _from_ Sportal. You **can** change the subject though if you so choose.
![Custom user](imgs/customUser.png)

Any users added will automatically be created on the tenant and will have their assigned groups.
