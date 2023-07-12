# 브랜치 전략

## Git Flow 기반

이름 | 역할 | 규칙
-- | -- | --
main | 주요 브랜치 | 운영 브랜치(단일 브랜치), 삭제하지 않는다. 배포할 수 있는 브랜치
release | QA 브랜치 | dev에서 브랜치 생성한다. main에 merge되면 삭제한다. 2주 단위로 dev에서 merge한다.
hotfix | 버그, 에러 수정 브랜치 | 운영중인 브랜치의 치명적인 bug를 수정하기 위한 브랜치,  bug를 수정하면 main브랜치와 dev 브랜치에 merge함. 그 후 삭제한다. |  
develop | 개발 브랜치 | 단일 브랜치, 삭제하지 않는다, 기능 개발이 완료되면 merge되는 브랜치로 처음에는 main에서 브랜치 생성한다.
feature | 기능개발 브랜치 | 이슈 단위로 dev에서 브랜치 생성한다. dev에 merge되면 삭제한다.

## 브랜치명

type/#{issue_number}_content

e.g. feat/#33_기능_추가

## 규칙

모든 merge는 **Squash and merge**로 진행한 후, merge된 브랜치는 삭제한다.

이유) 지저분한 커밋 내역을 하나의 커밋으로 묶어 develop 에 병합하면서, develop에는 기능 단위로 커밋이 추가되도록 정리할 수 있다.


# 컨벤션

![image](https://github.com/woowacourse-teams/2023-edonymyeon/assets/8490058/64a17e3a-b48d-44ab-873d-9a28b0dadedb)

## 규칙

- 맨 끝에 점 찍지 않기
- 콜론(:) 왼쪽에 빈 칸 띄우지않기 / 오른쪽은 한 칸 띄우기
- 명사형으로 문장 끝내기

*커밋메세지 멀써야할지 모르면 슬랙에 물어보기*

## 예시

```
feat: 회원 가입 기능 구현

애플 회원가입 기능을 구현하였다.
```