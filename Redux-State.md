```
{
    session: {
        user: { user object }
    },

    profile: {
        user: { user object },
        lists: {
            #: { list object },
            #: { list object },
            ...
        }
    },

    public: {
        users: { 
            #: { user object },
            #: { user object },
            ...
        },
        lists: {
            #: { list object },
            #: { list object },
            ...
        }
    },

    following: {
        users: { 
            #: { user object },
            #: { user object },
            ...
        },
        lists: {
            #: { list object },
            #: { list object },
            ...
        }
    }
}
```