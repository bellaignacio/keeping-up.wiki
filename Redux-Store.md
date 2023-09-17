```
{
    session: {
        user: { user object },
        users: { 
            #: { user object },
            #: { user object },
            ...
        },
        lists: {
            #: { list object },
            #: { list object },
            ...
        },
    },

    user: {
        followings: { 
            #: { user object },
            #: { user object },
            ...
        },
        followers: { 
            #: { user object },
            #: { user object },
            ...
        },
        public: { 
            #: { user object },
            #: { user object },
            ...
        },
        profile: { user object }
    },

    list: {
        followings: {
            #: { list object },
            #: { list object },
            ...
        },
        public: {
            #: { list object },
            #: { list object },
            ...
        },
        profile: {
            #: { list object },
            #: { list object },
            ...
        },
        current: { list object }
    }
}
```