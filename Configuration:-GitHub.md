# Configuration: GitHub

```
github = {
    'username': '<username>', # or entry.username,
    'password': '<password>', # or entry.password,
    'max_count': <max item count>,
    'accepted_types': {
        'CommitCommentEvent': True,
        'CreateEvent': True,
        'DeleteEvent': True,
        'ForkEvent': True,
        'GollumEvent': True,
        'IssueCommentEvent': True,
        'IssuesEvent': True,
        'MemberEvent': True,
        'PublicEvent': True,
        'PullRequestEvent': True,
        'PullRequestReviewCommentEvent': True,
        'PushEvent': True,
        'ReleaseEvent': True,
        'WatchEvent': True,
    }
}
```

The GitHub module also want the username and password of the user to access even private events on the timeline.

The max_count variable shows how many cards will be shown on the dashboard.

With the accepted_types one can configure which events you want to receive. The DeleteEvent and the ReleaseEvent won't be shown on the dashboard, but can be accessed by removing the '#' in the m_github.py file. Until now the text of these events couldn't be obtained.