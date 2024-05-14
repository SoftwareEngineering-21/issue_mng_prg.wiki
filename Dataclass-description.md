## User
```
private String userID
```

## ProjectID
```
private int projectID
```

## Project
```
private projectID ID
private String title
private String description
private User admin
```

## IssueID
```
private int issueID
```

## Issue
```
private IssueID ID
private String title   
private String description   
private int status
private User assignee
private User reporter
private User fixer
private int priority
private Comment[] comments
```

## CommentID
```
private int commentID
```

## Comment
```
private CommentID ID
private IssueID issueID
private String text
private Date date
private User author
```

## Date 
```
private String time
```
