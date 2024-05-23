## DB Table detail
java convetion을 지킴 <br>
**_id 는 전부 ID 로 작성_**
#### Project

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | INT    |  primary key = True    |
> | `title` | VARCHAR(100)  | nullable = False |
> | `description` | TEXT  | nullable = False |
> | `adminID` | VARCHAR(45)  | nullable = False, Foreign Key from user ID |

---
#### Issue

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | INT    |  primary key = True    |
> | `title` | VARCHAR(100)  | nullable = False  |
> | `description` | TEXT  | nullable = False  |
> | `reporter` | VARCHAR(45)  | nullable = False, Foreign Key from user |
> | `assignee` | VARCHAR(45)  | **nullable = True**, Foreign Key from user |
> | `fixer` | VARCHAR(45)  | **nullable = True,** Foreign Key from user |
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
      <td>open (개설)</td>
    </tr>
    <tr>
      <td>1</td>
      <td>In progress (진행중)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>resolved (해결)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>reopened (재오픈)</td>
    </tr>
    <tr>
      <td>4</td>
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
> | `projectIDFK`   | INT    |  (multi) primary key = True, Foreign Key from ProjectDB  |
> | `issueIDFK` | INT  | (multi) primary key = True, Foreign Key from issue|

---
#### User

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`   | VARCHAR(45)   |  primary key = True    |
> | `password` | VARCHAR(100)  | nullable = false |

---
#### Authority

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`      | int      | Primary Key |
> | `userID`   | VARCHAR(45)   |  nullable = False, Foreign Key from user|
> | `projectID` | INT |  nullable = false, Foreign Key from project|
> | `auth` | INT | (multi) primary key = True, nullable = false |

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
> | `reporterComment` | VARCHAR(45) | nullable = false, Foreign Key from user |
> | `createdAt` | TIMESTAMP | nullable = false |

---
#### ICRelation
Issue and Comment relation

> | Column | Attribute | element |
> | -------   |  ------- |  --------- |
> | `ID`        | INT    | primary key = True |
> | `issueID`   | INT    |  Foreign Key from issue  |
> | `commentID` | INT  | Foreign Key from Comment |