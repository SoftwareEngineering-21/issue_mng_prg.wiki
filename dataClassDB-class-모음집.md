## 규칙
java annotation 사용
(@getter, @setter)
기본적으로 user 제외 ID 는 생성자에서 제외됨

## UserDB class
얘는 생성할 때 id 넣어줘야 함!
### filed
```
private String ID
private String pw
```

## ProjectDB class
### field
```
private int ID
private String title
private String description 
private String adminID
```


## IssueDB class
* 생성자 사용법(assignee fixer null로 던지기 - nullable 이라 ㄱㅊ)

### field
```
private int ID; 
private String title; 
private String description; 
private String reporter; 
private String assignee; 
private String fixer; 
private int type; 
private int priority; 
private int status; 
private Timestamp createdAt; 
```

## PIRelationDB class
### field
```
private int ID
private int projectIDFK
private int issueIDFK
```

## AuthorityDB class
### field
```
private int ID;
private String userID; 
private int projectID; 
private int auth;
```

## CommentDB class
얘는 생성자에서 id 빠질 예정 (field에는 존재 but id는 db에서 auto increase로 다룰거임)
### field
```
private int ID; 
private String text; 
private String reporterCOmment; 
private Timestamp createdAt; 
```

## ICRelationDB class
### field
```
private int ID;
private int issueID; 
private int commentID; 
```
