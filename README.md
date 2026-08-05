# cocoslab-legal

CocosLab 앱들의 이용약관·개인정보처리방침을 GitHub Pages로 게시하는 저장소.

앱 심사에 링크가 **필수**이므로 앱보다 먼저 게시되어야 한다.

## 구조

```
index.md              앱 목록
exammode/terms.md     시험모드 이용약관      → /exammode/terms/
exammode/privacy.md   시험모드 개인정보처리방침 → /exammode/privacy/
_layouts/default.html 렌더링 레이아웃
assets/style.css      스타일 (다크모드·모바일 대응)
```

앱이 늘어나면 `<앱이름>/` 폴더를 추가하고 `index.md`에 항목을 넣는다.
각 문서의 front matter `permalink`이 최종 URL을 결정한다.

테마를 쓰지 않는다 — 테마 업데이트에 문서 모양이 흔들리지 않게 하기 위함이다.

## 게시 방법

```bash
gh repo create cocoslab-legal --public --source=. --remote=origin --push
```

푸시 후 GitHub → Settings → Pages → Source를 **Deploy from a branch**,
브랜치 `main`(기본 브랜치) / 폴더 `/ (root)`로 지정한다. 1~2분 뒤 게시된다.

주소: `https://<GitHub 사용자명>.github.io/cocoslab-legal/exammode/privacy/`

## 게시 전 채울 것

전 문서에서 대괄호 자리를 실제 값으로 교체한다.

- `[YYYY년 M월 D일]` — 시행일
- `[개발자명/상호]`
- `[이름]` — 개인정보 보호책임자
- `[문의 이메일]`
- `[해당 시 기재...]` — 사업자등록번호 (개인 개발자는 생략 가능)

```bash
grep -rn "\[" --include="*.md" . | grep -v README
```

## 게시 후 반영할 곳

| 위치 | 값 |
|---|---|
| `ExamMode/Shared/AppLinks.swift` | `terms`, `privacy` URL |
| App Store Connect → 앱 정보 | 개인정보처리방침 URL |
| App Store Connect → 라이선스 계약 | 이용약관 URL (자체 EULA를 쓸 경우) |

## 주의

- 약관의 **가격·구독 기간·무료 체험 조건은 App Store Connect 등록값과 정확히 일치**해야 한다. 불일치는 심사 반려 사유다.
- 개인정보처리방침은 앱이 **네트워크 통신·서버·분석 도구를 쓰지 않는다**는 사실에 근거해 작성됐다. 분석·크래시 리포팅·백업 동기화·광고 중 하나라도 도입하면 문서와 App Store Connect의 앱 개인정보 설문을 함께 고쳐야 한다.
