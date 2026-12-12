# Claude Skills

누구나 가져다 쓸 수 있는 Claude 스킬 모음이에요.

## 스킬 목록

| 스킬 | 하는 일 |
|---|---|
| [event-prep](skills/event-prep/SKILL.md) | 세미나·토크·포럼 같은 행사를 혼자서도 준비할 수 있게 돕는 스킬이에요. 운영판, 기획안, 연사 자료 요청, 행사 홈페이지, A3 포스터, 구글폼 사전등록, 리마인드 문구까지 같은 순서로 만들어요. |

## event-prep 쓰는 법

설치한 뒤 Claude에게 한 줄로 시작하면 돼요.

```
새 행사 시작: 커리어 토크 Vol.1, 3월 14일(토) 오후 2시, 성수동 ○○라운지
```

Claude가 빠진 정보(대상, 인원, 연사 수, 참가비 등)를 한 번에 묻고, 행사일에서 거꾸로 일정을 잡은 뒤 단계별로 함께 준비해요.

1. 행사 생성: 자료 폴더, 운영판, 역산 일정
2. 기획안
3. 연사 자료 요청과 취합
4. 행사 홈페이지
5. A3 포스터(인쇄용)
6. 구글폼 사전등록(Apps Script)
7. 홍보와 당일 운영

Google Drive와 Calendar를 연결해 두면 폴더·문서·일정까지 Claude가 직접 만들어요. 연결이 없어도 파일로 만들어 줘요.

## 설치

### Claude 앱(claude.ai)

1. 이 저장소에서 **Code → Download ZIP**으로 내려받아요.
2. 압축을 풀고 `skills/event-prep` 폴더만 다시 zip으로 묶어요.
3. claude.ai → 설정 → 기능(Capabilities) → Skills에서 업로드해요.

### Claude Code

```bash
git clone https://github.com/wonjunhong-web/claude-skills.git
```

```bash
mkdir -p ~/.claude/skills && cp -r claude-skills/skills/event-prep ~/.claude/skills/
```

## 내 행사에 맞게 고치기

`skills/event-prep/SKILL.md`는 그냥 텍스트예요. 일정 기본값(D-26, D-14 등), 포스터 색, 등록폼 문항을 내 상황에 맞게 바꿔 쓰세요.

## 새 스킬 추가하기

`skills/<스킬이름>/SKILL.md`로 넣고 위 표에 한 줄 추가해요.
