# 브랜치 관리 규칙

## 1. 브랜치 구성

본 프로젝트는 dev 브랜치를 기본 브랜치로 사용합니다.

| 브랜치 | 역할 | 생성 기준 | 병합 대상 |
| --- | --- | --- | --- |
| dev | 개발 및 통합 | 기본 브랜치 | release |
| release | 운영 환경 배포 | 최초 배포 시 | - |
| feature/* | 신규 기능 개발 | dev | dev |
| fix/* | 버그 수정 | dev | dev |
| refactor/* | 코드 구조 개선 | dev | dev |
| docs/* | 문서 작성 및 수정 | dev | dev |
| test/* | 테스트 작성 및 수정 | dev | dev |
| chore/* | 기타 유지보수 | dev | dev |
| hotfix/* | 운영 환경 긴급 수정 | release | release |

## 2. 브랜치 명명 규칙

브랜치는 다음 형식으로 작성합니다.

`<type>/<issue-number>-<description>`

- type은 작업 유형에 따라 지정합니다.
- issue-number는 관련 Issue 번호를 사용합니다.
- description은 작업 내용을 간략하게 작성합니다.
  - description의 경우 작성하지 않아도 무방합니다.
- 영문 소문자와 숫자를 사용합니다.
- 단어는 하이픈(-)으로 구분합니다.

### 올바른 예시

- feature/12-user-login
- feature/15-create-post
- fix/23-invalid-access-token
- refactor/32-user-service
- docs/41-api-documentation
- chore/52-docker-compose

### 잘못된 예시

- feature/login
- feature/12_UserLogin
- feature/12
- test
- my-branch

## 3. 작업 브랜치 생성

작업을 시작하기 전에 최신 dev 브랜치를 가져옵니다.

```bash
git switch dev
git pull --ff-only origin dev
git switch -c feature/12-user-login
```

작업 브랜치를 원격 저장소에 등록합니다.

```bash
git push -u origin feature/12-user-login
```

## 4. 브랜치 관리 원칙

- dev와 release에 직접 Push하지 않습니다.
- 작업 브랜치는 가능한 한 하나의 Task Issue에 대응합니다.
- 작업 목적과 관련 없는 변경 사항은 별도의 브랜치에서 진행합니다.
- 작업이 완료된 브랜치는 병합 후 삭제합니다.
- 다른 팀원이 사용 중인 브랜치를 임의로 수정하지 않습니다.
- 공유 브랜치에 Force Push하지 않습니다.

## 5. 최신 변경 사항 반영

작업 중 dev 브랜치의 변경 사항이 필요한 경우 다음과 같이 반영합니다.

```bash
git fetch origin
git merge origin/dev
```

충돌이 발생한 경우 변경 사항을 확인하고 해결합니다.

다른 팀원이 작성한 코드의 의도를 파악하기 어려운 경우
해당 팀원과 논의한 후 충돌을 해결합니다.

## 6. 병합 정책

### dev

- Pull Request를 통해서만 병합합니다.
- 최소 1명의 승인이 필요합니다.
- 리뷰에서 요청된 필수 수정 사항을 반영해야 합니다.
- 필수 CI 검사가 존재하는 경우 모두 통과해야 합니다.
- 기본 병합 방식은 Merge Commit을 사용합니다.

### release

- 최초 운영 배포 시 생성합니다.
- 운영 환경에 배포할 코드를 관리합니다.
- 배포 단위로 Squash Merge를 진행합니다.
- 배포 완료 후 해당 커밋에 버전 태그를 생성합니다.

## 7. 긴급 수정

운영 환경에서 긴급한 문제가 발생한 경우
release 브랜치를 기준으로 hotfix 브랜치를 생성합니다.

```bash
git switch release
git pull --ff-only origin release
git switch -c hotfix/72-login-failure
```

수정 완료 후 release에 Pull Request를 생성합니다.

운영 환경에 반영된 수정 사항은 dev에도 반영하여
이후 배포에서 동일한 문제가 재발하지 않도록 합니다.