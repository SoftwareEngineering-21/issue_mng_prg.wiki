## 변경. 로직은 db로 부터 DBManager로 소환하는걸로. (아래 class 무시)

### Project
```
public ProjectID createProject(String title, String description, UserID adminID)
public Project readProject(ProjectID projectID)
public List<Project> readProjectList(UserID userID)
public void updateProject(ProjectID projectID, String title, String description)
public void deleteProjectService(ProjectID projectID)
```

### user
현재 존재하긴 하지만, 규리가 만들어둔게 있어서 일단 패스
```

```

### authority
```
public void createAuthority(UserID userID, ProjectID projectID, int auth)
public List<List<UserID>> readAuthorityListbyProject(ProjectID projectID)
public Authority readAuthorityListbyAll(UserID userID, ProjectID projectID)
public void deleteAuthority(UserID userID, ProjectID projectID, int auth)
```

### issue
```
public IssueID createIssue(ProjectID projectIDFK,String title, String description, UserID reporter, UserID assignee, UserID fixer, int type, int priority, int status)
public Issue readIssue(IssueID issueID)
public List<Issue> readIssueList(ProjectID projectIDFK, UserID reporter, UserID assignee, Integer status, String sortOrder)
public void updateIssueService(IssueID ID, String title, String description, UserID reporter, UserID assignee, UserID fixer, Integer type, Integer priority, Integer status)
public void deleteIssue(IssueID ID)
```


### Comment
```
public CommentID createComment(IssueID issueID, String text, UserID author)public Comment readComment(CommentID commentID)
public List<Comment> readCommentList(IssueID issueID)
public void updateComment(CommentID commentID, String text)
public void deleteComment(CommentID commentID)
```

### Relation 들
얘네들은 db에서만 사용할 것 같아서 최종 Service 단에는 올려두지 않음. (필요하다고 하면 올려두겠음)


