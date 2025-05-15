# Commit Convention


Tag | Content
-- | --
feat | 기능 추가
fix | 버그 수정
refactor | 리팩토링 (함수 분리/이름수정 등 실행 결과의 변경 없이 코드 구조를 재조정)
style | 스타일 (코드 컨벤션 수정: 비즈니스 로직에 변경 없음)
add | feat 이외의 부수적인 코드 추가, 라이브러리 추가, 새로운 파일 생성 시
docs | 문서 (README 등 문서 추가/수정/삭제)
test | 테스트 (테스트 코드 추가/수정/삭제: 비즈니스 로직에 변경 없음)
chore | 기타 사소한 변경사항 (빌드 스크립트 수정 등)

```
# <커밋_타입>(<영향_범위>): <제목>
      │        │             │
      │        │             └─⫸ 수정사항 한줄 요약
      │        │
            │        └─⫸ 영향받은 서비스: backend|frontend|...
             │
             └─⫸ 수정 종류: feat|fix|refactor|style|add|docs|test|chore

##### 제목은 최대 50 글자까지만 입력 ##############
```

```
# 본문은 위에 작성
######## 본문은 한 줄에 최대 72 글자까지만 입력 ########################### -> |
```

```
해결 - 해결한 이슈 ID
관련 - 해당 커밋에 관련된 이슈 ID
참고 - 참고할만한 이슈 ID
# 꼬릿말은 아래에 작성: ex) #이슈 번호1 , #이슈 번호2
```

```
* 제목 첫 글자를 대문자로
* 제목은 명령문으로
* 제목 끝에 마침표(.) 금지
* 제목과 본문을 한 줄 띄워 분리하기
* 본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
* 본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
```

- 예시

```
:sparkles: feat(backend): 그룹 신규 멤버 초대기능 추가 (#123)

그룹 신규 멤버 초대기능 추가
  - 특정 그룹에 신규 멤버를 초대할 수 있는 기능 추가

해결: #123
```

***


## Emoji


아이콘 | 코드 | 설명 | 원문
-- | -- | -- | --
🎨 | `:art:` | 코드의 구조/형태 개선 | Improve structure / format of the code.
⚡️ | `:zap:` | 성능 개선 | Improve performance.
🔥 | `:fire:` | 코드/파일 삭제 | Remove code or files.
🐛 | `:bug:` | 버그 수정 | Fix a bug.
🚑 | `:ambulance:` | 긴급 수정 | Critical hotfix.
✨ | `:sparkles:` | 새 기능 | Introduce new features.
📝 | `:memo:` | 문서 추가/수정 | Add or update documentation.
💄 | `:lipstick:` | UI/스타일 파일 추가/수정 | Add or update the UI and style files.
🎉 | `:tada:` | 프로젝트 시작 | Begin a project.
✅ | `:white_check_mark:` | 테스트 추가/수정 | Add or update tests.
🔒 | `:lock:` | 보안 이슈 수정 | Fix security issues.
🔖 | `:bookmark:` | 릴리즈/버전 태그 | Release / Version tags.
💚 | `:green_heart:` | CI 빌드 수정 | Fix CI Build.
📌 | `:pushpin:` | 특정 버전 의존성 고정 | Pin dependencies to specific versions.
👷 | `:construction_worker:` | CI 빌드 시스템 추가/수정 | Add or update CI build system.
📈 | `:chart_with_upwards_trend:` | 분석, 추적 코드 추가/수정 | Add or update analytics or track code.
♻️ | `:recycle:` | 코드 리팩토링 | Refactor code.
➕ | `:heavy_plus_sign:` | 의존성 추가 | Add a dependency.
➖ | `:heavy_minus_sign:` | 의존성 제거 | Remove a dependency.
🔧 | `:wrench:` | 구성 파일 추가/삭제 | Add or update configuration files.
🔨 | `:hammer:` | 개발 스크립트 추가/수정 | Add or update development scripts.
🌐 | `:globe_with_meridians:` | 국제화/현지화 | Internationalization and localization.
💩 | `:poop:` | 똥싼 코드 | Write bad code that needs to be improved.
⏪ | `:rewind:` | 변경 내용 되돌리기 | Revert changes.
🔀 | `:twisted_rightwards_arrows:` | 브랜치 합병 | Merge branches.
📦 | `:package:` | 컴파일된 파일 추가/수정 | Add or update compiled files or packages.
👽 | `:alien:` | 외부 API 변화로 인한 수정 | Update code due to external API changes.
🚚 | `:truck:` | 리소스 이동, 이름 변경 | Move or rename resources (e.g.: files paths routes).
📄 | `:page_facing_up:` | 라이센스 추가/수정 | Add or update license.
💡 | `:bulb:` | 주석 추가/수정 | Add or update comments in source code.
🍻 | `:beers:` | 술 취해서 쓴 코드 | Write code drunkenly.
🗃 | `:card_file_box:` | 데이버베이스 관련 수정 | Perform database related changes.
🔊 | `:loud_sound:` | 로그 추가/수정 | Add or update logs.
🙈 | `:see_no_evil:` | .gitignore 추가/수정 | Add or update a .gitignore file.

