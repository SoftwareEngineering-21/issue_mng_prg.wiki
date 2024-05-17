## 규칙
java annotation 사용
(@getter, @setter)

## UserDB class
얘는 생성할 때 id 넣어줘야 함!
### filed
```
private String id 
private String pw
```

## ProjectDB class
### field
```
private int id
private String title
private String description 
private String adminId
```


## IssueDB class
얘는 생성자에서 id 빠질 예정 (field에는 존재 but id는 db에서 auto increase로 다룰거임)
* 생성자 사용법(id, fixer 초기생성 없음, assignee는 선택적 생성 가능)
* 생성자 수정됨 (20240517)
```
IssueDB a = new IssueDB(title, description, reporter, assignee, type, priority, status, date);
or
IssueDB a = new IssueDB(title, description, reporter, type, priority, status, date);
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

## PIRelationDB class
### field
```
private int projectId 
private int issueId 
```

## AuthorityDB class
### field
```
private String userId; 
private int projectId; 
private int auth;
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

## ICRelationDB class
### field
```
private int issueId; 
private int commentId; 
```
