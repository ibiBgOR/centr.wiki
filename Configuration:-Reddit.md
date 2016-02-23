# Configuration: Reddit

```
reddit = {
    'subreddits': [
        {'name': '<subredditname>', 'max_count': <max item count>},
    ],
    'users': [
        {'name': '<username>', 'max_count': <max item count>},
    ],
}
```

For each subreddit you want to follow you have to add an element to the subreddits array.
Each element must have a name (e.g. 'coolgithubprojects') and a max_count (how much items you want to see)

For each user you want to follow you have to add an element to the users array.
Each element must have a name (e.g. your own) and a max_count (for how much items you want to see)