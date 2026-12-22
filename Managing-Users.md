When it comes to managing the users shown in Sportal, you have the ability to add from a 'preset' list of users (great for demoing), or adding your own custom user (great for testing). You start by clicking the `Add user` button, which will open the `New user` dialog screen.
![New user](imgs/newUser.png)

On this page, you can add one of the default personas (listed below), or your own user.  
**Personas:**

```
[
    {
        "name": "Emily Tiernen",
        "email": "emily.tiernen@saaspersonas.dev",
        "subject": "sportal-e797d094-716a-436d-a56b-e67144c5fbb4",
        "groups": ["Executive", "North", "South"]
    },
    {
        "name": "Landon Bozak",
        "email": "landon.bozak@saaspersonas.dev",
        "subject": "sportal-91a34244-b089-43b2-a08e-069df72eb1c5",
        "groups": ["Sales", "North", "South", "Marketing"]
    },
    {
        "name": "Claire Palmer",
        "email": "claire.palmer@saaspersonas.dev",
        "subject": "sportal-80ae665b-6f3c-4b7b-a020-eef0ceabd27f",
        "groups": ["Sales", "South", "Marketing"]
    },
    {
        "name": "Ryan Caruso",
        "email": "ryan.caruso@saaspersonas.dev",
        "subject": "sportal-653058f0-f910-44c7-9799-151f8b8e7436",
        "groups": ["Supply Chain"]
    },
    {
        "name": "Jonathan Sway",
        "email": "jonathan.sway@saaspersonas.dev",
        "subject": "sportal-2cd2018a-75ee-4a38-b97e-b7f36a698f34",
        "groups": ["Qlik Developer", "IT"]
    },
    {
        "name": "Jerry Bly",
        "email": "jerry.bly@saaspersonas.dev",
        "subject": "sportal-3e763aba-08b2-40b0-975d-8845c1d666e3",
        "groups": ["External"]
    },
    {
        "name": "Ted Graff",
        "email": "ted.graff@saaspersonas.dev",
        "subject": "sportal-6d61a4e2-bcf1-4bae-934b-0af5206f218d",
        "groups": ["Qlik Developer", "IT"]
    }
]
```

If you are adding your own user, you must enter a name and email. The `Subject` will be auto-generated. **If** the subject starts with `sportal`, you will also have the ability to delete this user at a later date _from_ Sportal. You **can** change the subject though if you so choose.
![Custom user](imgs/customUser.png)

If you create a user with one of the persona subjects, the user will inherit their avatar.

Any users added will automatically be created on the tenant and will have their assigned groups.

When looking for the sportal personas on a tenant, the easiest way is to just search `sportal` in the users list.
