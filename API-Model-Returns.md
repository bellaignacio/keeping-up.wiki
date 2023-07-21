`user object`
`{`
    `id`
    `email`
    `username`
    `name`
    `bio`
    `image_url`
    `is_public`
    `hashed_password`
    `followings: [`
        `{ user object },`
        `{ user object },`
        `...`
    `]`
    `followers: [`
        `{ user object },`
        `{ user object },`
        `...      `
    `]`
    `lists: [`
        `{ list object },`
        `{ list object },`
        `...`
    `]`
    `created_at`
    `updated_at`
`}`

`following object`
`{`
    `id`
    `user_id`
    `following_id`
    `user: { user object }`
    `following: { user object }`
    `created_at`
    `updated_at`
`}`

`list object`
`{`
    `id`
    `title`
    `caption`
    `image_url`
    `order`
    `user_id`
    `user: { user object }`
    `list_style : { list_style object }`
    `list_items: [`
        `{ list_item object },`
        `{ list_item object },  `
        `...`
    `]`
    `comments: [`
        `{ comment object }, `
        `{ comment object }, `
        `...`
    `]`
    `likes: [`
        `{ like object }, `
        `{ like object }, `
        `...`
    `]`
    `created_at`
    `updated_at`
`}`

`list_item object`
`{`
    `id`
    `description`
    `list_id`
    `is_complete`
    `created_at`
    `updated_at`
`}`

`list_style object`
`{`
    `id`
    `list_id`
    `title_font`
    `title_size`
    `title_style`
    `title_weight`
    `title_color`
    `title_align`
    `li_font`
    `li_size`
    `li_style`
    `li_weight`
    `li_color`
    `li_marker`
    `li_completed_style`
    `li_completed_weight`
    `li_completed_color`
    `li_completed_decoration`
    `created_at`
    `updated_at`
`}`

`comment object`
`{`
    `id`
    `comment`
    `user_id`
    `list_id`
    `user: { user object }`
    `created_at`
    `updated_at`
`}`

`like object`
`{`
    `id`
    `user_id`
    `list_id`
    `user: { user object }`
    `created_at`
    `updated_at`
`}`