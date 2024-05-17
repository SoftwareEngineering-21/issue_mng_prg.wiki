## 규칙
getter - readField()  <br>
setter - updateField(type field)

## UserDB class
얘는 생성할 때 id 넣어줘야 함!
### filed
```
private String id 
private String pw
```

### method
```
public String readId() 
public String readPw() 
public void updateId(String id) 
public void updatePw(String pw)
```

## ProjectDetailDB class
### field
```
private int id
private String title
private String description 
private String adminId
```
### method
```
public int readId() 
public String readTitle() 
public String readDescription()
public String readAdminId()
public void updateId(int id)
public void updatePw(String title) 
public void updateDescription(String description) 
public void updatePw(String adminId)
```

## IssueDB class
얘는 생성자에서 id 빠질 예정 (field에는 존재 but id는 db에서 auto increase로 다룰거임)
* 생성자 사용법(assignee랑 fixer 없을 경우 해당 부분만 지우면 됨)
```
IssueDB a = new IssueDB.Builder(id, title, description, reporter, type, priority, status, date).assignee(assignee).fixer(fixer).build();
or
IssueDB a = new IssueDB.Builder(id, title, description, reporter, type, priority, status, date).build();
or
IssueDB a = new IssueDB.Builder(id, title, description, reporter, type, priority, status, date).assignee(assignee).build();
```
### field
```
private int id; 
private String title; 
private String description; 
private String reporter; 
private String assignee; 
private String fixer; 
private int type; 
private int priority; 
private int status; 
private String date; 
```

### method
```
public int readId()
public String readTitle() 
public String readDesription() 
public String readReporter()  
public String readAssignee() 
public String readFixer() 
public int readType()  
public int readPriority()  
public int readstatus()  
public String readDate()  
public void updateId(int id)  
public void updateTitle(String title) 
public void updateDescription(String description) 
public void updateReporter(String reporter)
public void updateAssignee(String assignee) 
public void updateFixer(String fixer)  
public void updateType(int type) 
public void updatePriority(int priority) 
public void updateStatus(int status) 
public void updateType(String date) 
```

## PIRelationDB class
### field
```
private int projectId 
private int issueId 
```

### method
```
public int readProjectId() 
public int readIssueId() 
public void updateProjectId(int projectId) 
public void updateIssueId(int issueId)
```

## AuthorityDB class
### field
```
private String userId; 
private int projectId; 
private int auth;
```

### method
```
public String readUserId() 
public int readProjectId() 
public int readAuth() 
public void updateUserId(String userId) 
public void updateProjectId(int projectId) 
public void updateAuth(String auth)
```

## CommentDB class
얘는 생성자에서 id 빠질 예정 (field에는 존재 but id는 db에서 auto increase로 다룰거임)
### field
```
private int id; 
private String text; 
private String reporter; 
private String date; 
```

### method
```
public int readId() 
public String readText()
public String readReporter() 
public String readDate() 
public void updateId(int id)
public void updateText(String text) 
public void updateReporter(String reporter)
public void updateDate(String date) 
```

## ICRelationDB class
### field
```
private int issueId; 
private int commentId; 
```

### method
````
public int readIssueId()
public int readCommentId() 
public void updateIssueId(int issueId) 
public void updateCommentId(int commentId) 
```