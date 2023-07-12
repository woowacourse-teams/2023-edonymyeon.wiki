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

e.g. feat/#33_



# 컨벤션