Welcome to the temp-name wiki!

- \[ 목차 \]
- [PR convention](#pr-convention)
- [Code convention](#code-convention)
- [커밋 컨벤션](#커밋-컨벤션)
  * [커밋 imoji](#커밋-imoji)

## PR convention

```
//
## PR 체크리스트
다음 요구사항을 충족하는지 확인해주세요

- [ ] 커밋메세지 규칙을 따릅니다.

## PR 유형
어떤 변경사항이 있는지 모두 체크해 주세요

- [ ] 기능구현
- [ ] 버그픽스
- [ ] 리팩토링
- [ ] 문서 변경
- [ ] 레이아웃
- [ ] 기타

## 변경사항 작성
변경사항의 상세 정보를 작성해주세요.

-기능
<!!!작성부분!!!>
-설명
<!!!작성부분!!!>
```

## Code convention

<details>
<summary>펼치기/접기</summary>

  | 스타일 | 예시
-- | -- | --
클래스 이름 | PascalCase | class MainActivity
함수 이름 | camelCase, 동사가 앞으로 | fun setPost
변수 이름 | camelCase | private var userData
문자열 리소스 이름 | snake_case, 모두 소문자 | <string name="main_naebaecam">내배캠동</string>
문자열 이름 | (페이지_)용도 | item_main_post ← 리사이클러뷰의 아이템 레이아웃일때
레이아웃 ID | 속성_페이지_위치 | cl_signup_name ← ConstraintLayout signup 페이지의 name을 나타냄
뷰 ID | 속성_페이지_용도(_사용방법) | et_signup_name ← editText signup페이지의 name을 나타냄
리스트 내 변수 | 엔터로 정리 | listof(”abc”, \n “bca”)
enum class 내 변수 이름 | 모두 대문자 | enum class EditType{ NAME, ID, EMAIL_ID, EMAIL, PASSWORD }
drawable 내 이미지 이름 | img(_위치)_용도 | img_main_like (메인페이지 좋아요 이미지)
drawable 내 셀렉터 이름 | selector(_위치)_용도 | selector_detail_like
drawable 내 아이콘 이름 | ic(_위치)_용도 | ic_main_notice
by lazy | 엔터로 구분 | private val binding by lazy { \n ActivityMain… \n }
조건이 3개 이상일 때 | when 사용 | else if 쓰지 않기
코드 한 줄을 여러 줄로 작성하는 경우 | 안드로이드 스튜디오의 흰 줄을 넘어가는 경우 | 기본적인 코드 정리 : CTRL + ALT + L

</details>

## 커밋 컨벤션

<details>
<summary>펼치기/접기</summary>

태그 이름 | 설명
-- | --
Feat | 새로운 기능을 추가할 경우
Fix | 버그를 고친경우
Layout | 레이아웃 xml 파일 변경
Design | 사용자 UI 디자인 변경
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
Refactor | 프로덕션 코드 리팩토링
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Comment | 필요한 주석 추가 및 변경
Docs | README 문서를 수정한 경우
Test | 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
Chore | 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
Remove | 파일을 삭제하는 작업만 수행한 경우

</details>

### 커밋 imoji

<details>
<summary>펼치기/접기</summary>

Emoji | Description
-- | --
🎨 | 코드의 형식 / 구조를 개선 할 때
📰 | 새 파일을 만들 때
📝 | 사소한 코드 또는 언어를 변경할 때
🐎 | 성능을 향상시킬 때
📚 | 문서를 쓸 때
🐛 | 버그 reporting할 때, @FIXME 주석 태그 삽입
🚑 | 버그를 고칠 때
🐧 | 리눅스에서 무언가를 고칠 때
🍎 | Mac OS에서 무언가를 고칠 때
🏁 | Windows에서 무언가를 고칠 때
🔥 | 코드 또는 파일 제거할 때 , @CHANGED주석 태그와 함께
🚜 | 파일 구조를 변경할 때 . 🎨과 함께 사용
🔨 | 코드를 리팩토링 할 때
☔️ | 테스트를 추가 할 때
🔬 | 코드 범위를 추가 할 때
💚 | CI 빌드를 고칠 때
🔒 | 보안을 다룰 때
⬆️ | 종속성을 업그레이드 할 때
⬇️ | 종속성을 다운 그레이드 할 때
⏩ | 이전 버전 / 지점에서 기능을 전달할 때
⏪ | 최신 버전 / 지점에서 기능을 백 포트 할 때
👕 | linter / strict / deprecation 경고를 제거 할 때
💄 | UI / style 개선시
♿️ | 접근성을 향상시킬 때
🚧 | WIP (진행중인 작업)에 커밋, @REVIEW주석 태그와 함께 사용
💎 | New Release
🔖 | 버전 태그
🎉 | Initial Commit
🔈 | 로깅을 추가 할 때
🔇 | 로깅을 줄일 때
✨ | 새로운 기능을 소개 할 때
⚡️ | 도입 할 때 이전 버전과 호환되지 않는 특징, @CHANGED주석 태그 사용
💡 | 새로운 아이디어, @IDEA주석 태그
🚀 | 배포 / 개발 작업 과 관련된 모든 것
🐘 | PostgreSQL 데이터베이스 별 (마이그레이션, 스크립트, 확장 등)
🐬 | MySQL 데이터베이스 특정 (마이그레이션, 스크립트, 확장 등)
🍃 | MongoDB 데이터베이스 특정 (마이그레이션, 스크립트, 확장 등)
🏦 | 일반 데이터베이스 별 (마이그레이션, 스크립트, 확장명 등)
🐳 | 도커 구성
🤝 | 파일을 병합 할 때

</details>

<br><br><br>

( 목차 생성: http://ecotrust-canada.github.io/markdown-toc/ )
