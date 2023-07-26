```
{
    session: {
        user: { user object }
    },

    follow: {
        followings: {
            1: { user object },
            3: { user object },
            ...
        },
        followers: {
            2: { user object },
            4: { user object },
            ...
        }
    },

    list: {
        userLists: {
            1: { list object },
            3: { list object },
            ...
        },
        publicLists: {
            2: { list object },
            4: { list object },
            ...
        },
        followingLists: {
            5: { list object },
            7: { list object },
            ...
        },
        profileLists: {
            6: { list object },
            8: { list object },
            ...
        }
    }
}
```