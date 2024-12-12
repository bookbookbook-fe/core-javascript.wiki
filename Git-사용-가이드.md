# Git 사용 가이드

## PR 올리는 방법
1. 레포지토리를 Fork 합니다
2. 작업할 내용을 커밋합니다
3. PR을 생성합니다
   - PR 제목은 `[N주차] 챕터명 - 이름`으로 통일합니다
   - PR 템플릿이 자동으로 적용됩니다
   - 템플릿이 보이지 않는다면 [PR 템플릿](https://github.com/bookbookbook-fe/core-javascript/blob/main/.github/PULL_REQUEST_TEMPLATE.md)을 참고해주세요

## Commit Convention
```
type: Subject
```

### Commit Types
- 📝 `docs`: 문서 추가/수정
- ✨ `feat`: 새로운 내용 추가
- 🐛 `fix`: 내용 오류 수정
- ♻️ `refactor`: 내용 리팩토링
- 🎨 `style`: 마크다운 스타일 수정
- 🔥 `remove`: 내용 삭제

### 예시
```
docs: 1장 데이터 타입 정리
feat: 실행 컨텍스트 내용 추가
fix: this 바인딩 설명 수정
```
### 스쿼시 머지
- PR 병합 시 스쿼시 머지를 사용합니다
- 모든 커밋 내역이 하나의 커밋으로 합쳐집니다
- PR 제목이 최종 커밋 메시지가 됩니다