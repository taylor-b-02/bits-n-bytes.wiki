## Session - Holds current logged in user
```Javascript
user: {
  bio: '',
  email: '',
  followers: [],
  following: [],
  id: num,
  image_ids: [],
  profile_url: '',
  username: ''
}
```

## Images - Holds all images that are loaded
```Javascript
images: {
  image_id: {
    caption,
    comments: {
      comment_id: comment
    },
    comments_count: num, 
    created_at: timestamp,
    id: num,
    image_url: '',
    likes_count: num,
    updated_at: timestamp,
    user: user,
    user_id: num
  },
}
```

## Users - Holds all users that are loaded
```Javascript
user: {
  user_id: {
    bio: '',
    email: '',
    followers: [],
    following: [],
    id: num,
    image_ids:[],
    profile_url: '',
    username: ''
  },
}
```

## Search - Holds all users that we searched for
```Javascript
results: {
  user_id: user
}
```

## Comments - Holds all comments that are loaded
```Javascript
comments: {
  comment_id: {
    content: '',
    created_at: timestamp,
    id: num,
    image_id: num,
    updated_at: timestamp
  }
}
```

## User Feed - Holds all images that the current logged in user sees
```Javascript
userFeed: {
  post_id: image
}
```
