## 변경. 로직은 db로 부터 DBManager로 소환하는걸로. (아래 class 무시)

## ~~ProjectDBService.java~~
~~ProjectDBService 객체를 생성한다.~~


_현재 readProjectListService 는 파라미터 변경될 예정 ~~(아직 반영 안됨)~~ 반영완료
```
public void createProjectService(String title, String description, User adminID)
public CompletableFuture<ProjectDB> readProjectService(User user)
public CompletableFuture<List<ProjectDB>> readProjectListService(User adminID)
public void updateProjectService(int ID, String title, String description)
public void deleteProjectService(User user)
```

## ~~UserDBService.java~~
~~UserDBService 객체를 생성한다.~~

+) user로 받고 user로 돌려주는거 논의하고 고치기
```
public Boolean checkRightPW(User user, String inputPW)
public void createUserService(String ID, String password)
public User readUserService(User user)
public void updateUserService(User user, String password, String newPW)
public void deleteUserSerivce(User user)
```
