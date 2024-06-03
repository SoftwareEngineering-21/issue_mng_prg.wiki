## DB Table detailhttps://github.com/SoftwareEngineering-21/issue_mng_prg/wiki/_new
java convetion을 지킴 <br>
**_id 는 전부 ID 로 작성_**
#### Project

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | INT    |  primary key = True    |
> | `title` | VARCHAR(100)  | nullable = False |
> | `description` | TEXT  | nullable = False |
> | `adminID` | VARCHAR(8)  | nullable = False, Foreign Key from UserDB  |

---
#### Issue

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | INT    |  primary key = True    |
> | `title` | VARCHAR(100)  | nullable = False  |
> | `description` | TEXT  | nullable = False  |
> | `reporter` | VARCHAR(8)  | nullable = False, Foreign Key from UserDB |
> | `assignee` | VARCHAR(8)  | **nullable = True**, Foreign Key from UserDB |
> | `fixer` | VARCHAR(8)  | **nullable = True,** Foreign Key from UserDB |
> | `type` | INT  | nullable = False |
> | `priority` | INT  | nullable = False |
> | `status` | INT  | nullable = False |
> | `createdAt` | TIMESTAMP  | nullable = False |

<details>
<summary>detail of <b> type, priority, status</b> </summary>

<li> type </li> <br>
<table>
    <tr>
      <th scope="col">INT num</td>
      <th scope="col">detail</td>
    </tr>
    <tr>
      <td>0</td>
      <td>Bug (문제점)</td>
    </tr>
    <tr>
      <td>1</td>
      <td>Improvement (개선사항)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>New Feature (새 기능)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Task (업무)</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Story (User Story)</td>
    </tr>
  </table>

<li> priority </li> <br>
<table>
    <tr>
      <th scope="col">INT num</td>
      <th scope="col">detail</td>
    </tr>
    <tr>
      <td>0</td>
      <td>Blocker (긴급)</td>
    </tr>
    <tr>
      <td>1</td>
      <td>Critical (심각)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>major (높음) (default)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>minor (보통)</td>
    </tr>
    <tr>
      <td>4</td>
      <td>trivial (낮음)</td>
    </tr>
  </table>

<li> status </li> <br>
<table>
    <tr>
      <th scope="col">INT num</td>
      <th scope="col">detail</td>
    </tr>
    <tr>
      <td>0</td>
      <td>new(개설)</td>
    </tr>
    <tr>
      <td>1</td>
      <td>assigned (진행중)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>fixed (고쳐짐)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>resolved (해결)</td>
    </tr>
    <tr>
      <td>4</td>
      <td>reopened (재오픈)</td>
    </tr>
    <tr>
      <td>5</td>
      <td>closed (종료)</td>
    </tr>
  </table>

</details>

---
#### PIRelation

Program and Issue Replation table

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | INT    |  primary key = True    |
> | `projectIDFK`   | INT    | Foreign Key from ProjectDB  |
> | `issueIDFK` | INT  | Foreign Key from IssueDB|

---
#### User

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | VARCHAR(8)   |  primary key = True    |
> | `password` | VARCHAR(100)  | nullable = false |

---
#### Authority

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`      | int      | Primary Key = True|
> | `userID`   | VARCHAR(8)   |  nullable = False, Foreign Key from UserDB|
> | `projectID` | INT |  nullable = false, Foreign Key from ProjectDB|
> | `auth` | INT | nullable = false |

<details>
<summary>detail of <b> auth </b> </summary>

<li> auth </li> <br>
<table>
    <tr>
      <th scope="col">INT num</td>
      <th scope="col">detail</td>
    </tr>
    <tr>
      <td>0</td>
      <td> player </td>
    </tr>
    <tr>
      <td>1</td>
      <td> developer </td>
    </tr>
    <tr>
      <td>2</td>
      <td> tester </td>
    </tr>
  </table>
</details>

---
#### Comment

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   |INT  | primary key = True    |
> | `text` | TEXT | nullable = false |
> | `reporterComment` | VARCHAR(8) | nullable = false, Foreign Key from UserDB |
> | `createdAt` | TIMESTAMP | nullable = false |

---
#### ICRelation
Issue and Comment relation

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`        | INT    | primary key = True |
> | `issueID`   | INT    |  Foreign Key from IssueDB  |
> | `commentID` | INT  | Foreign Key from CommentDB |