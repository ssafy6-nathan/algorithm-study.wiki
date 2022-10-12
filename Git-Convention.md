## branch 규칙

1. 각자 코드를 올리는 브랜치 이름은 자신의 이름초성을 딴 알파벳으로 한다.

- ex) 황정준 -> `HJJ`

<br>

2. 한주동안 사용했던 브랜치는 PR을 날린 후 merge되면 삭제해주고(local 브랜치도 삭제해야함) 다시 같은 이름의 브랜치를 생성해 진행

<br>
<br>

## commit message 규칙

- 커밋 메시지는 한글로 간결하게 작성한다. (자유롭게)

- ex) 유기농 배추 문제풀이

<br>
<br>

## pull request 규칙

1. PR 제목

- 문제풀이 PR : `[WeekNN] 홍길동 문제풀이 업로드` (ex - `[Week32] 황정준 문제풀이 업로드`)

- 그 외 PR : 자유롭게

<br>

2. PR 라벨

- `Solve` - 모든 문제를 풀었을 경우
- `Not Solve` - 한문제라도 못 푼 문제가 있을 경우
- `Java` - Java로 문제를 푼 경우
- `Python` - Python으로 문제를 푼 경우

ex)

![image](https://user-images.githubusercontent.com/47655983/155153833-da57eec1-0c90-4fea-9f4e-47d376b059eb.png)
> 우측에 보이는 Lavel 옆 톱니바퀴를 클릭해 적절한 라벨을 추가해준 뒤 `Create Pull Request` 버튼을 눌러준다.

<br>

3. PR merge는 자신을 제외한 4명의 코드리뷰 후 승인이 있어야 merge 할 수 있음

<br>
<br>

## PR 코드리뷰하는 법

1. 코드리뷰를 원하는 PR에 들어가서 `File changed` 클릭
![image](https://user-images.githubusercontent.com/47655983/155157111-c0bbb45c-5012-4f2b-b11f-7d6b3ebea074.png)

2. 올라온 코드를 홛인해서 좋은 코드나 개선할 수 있을 것 같은 코드엔 코맨트를 남겨줌 (참고 - [코드리뷰하는법](https://devlog-wjdrbs96.tistory.com/231))

3. 코드를 다 확인했으면 `File changed`탭의 우측 상단에 `Review changes` 클릭후 `Approve` 체크후 리뷰 최종 제출

![image](https://user-images.githubusercontent.com/47655983/155161024-d10a9f7d-f5d0-4173-9ba5-981052737ac4.png)