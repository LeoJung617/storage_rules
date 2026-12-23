# storage_rules

> **In English.** A rulebook for keeping personal documents in order, whichever storage holds them (a cloud drive, a local folder, anything with files and folders) and whoever does the filing (you or any AI agent). People drop files in an inbox without caring about format; agents file them, give each document a permanent id, and keep its change history inside the document. There is one core rulebook that everyone follows, plus small custom files for what differs per storage or service. The rules are in Korean. To set it up, ask your agent to read [AGENT_SETUP.md](AGENT_SETUP.md). License: MIT.

사람과 AI 에이전트가 **어떤 저장소에서든 같은 방식으로 문서를 정리하고 찾아 쓰게 하는 규칙**입니다. 구글 드라이브, 다른 클라우드, 내 컴퓨터 폴더 어디든 파일과 폴더만 있으면 쓸 수 있습니다.

## 어떻게 돌아가나

도서관에 비유하면 이렇습니다. 사람은 책을 반납함(`inbox/`)에 넣기만 합니다. 사서(에이전트)가 규칙집을 보고 등록 번호(`id`)를 붙여 알맞은 서가에 꽂습니다. 책이 다른 도서관으로 옮겨 가도 등록 번호와 이력이 책 안에 적혀 있어서 같은 책인 줄 알 수 있습니다.

1. 사람은 `inbox/`에 형식 없이 자유롭게 넣습니다.
2. 에이전트가 규칙을 읽고 `life/`, `projects/`, `private/`, `references/` 가운데 알맞은 곳으로 옮깁니다.
3. `life/`와 `projects/`의 문서에는 바뀌지 않는 `id`를 붙이고, 바뀐 기록을 문서 맨 끝에 쌓습니다.
4. 애매한 것은 추측하지 않고 그 자리에서 사람에게 묻습니다.
5. 찾아 달라고 하면 정해진 순서로 찾아 문서의 위치와 함께 답합니다.
6. 일을 마치기 전에 규칙을 지켰는지 다섯 가지를 스스로 확인하고 보고합니다.

## 무엇이 들어 있나

| 위치 | 내용 | 누가 쓰나 |
| --- | --- | --- |
| [rules/CORE_RULES.md](rules/CORE_RULES.md) | 원천 규칙. 특정 저장소나 서비스 이름이 나오지 않습니다 | 모두 |
| [custom/custom-google-drive.md](custom/custom-google-drive.md) | 구글 드라이브에서만 필요한 규칙 | 구글 드라이브를 쓸 때 |
| [custom/custom-project-playbook.md](custom/custom-project-playbook.md) | 프로젝트 문서를 [project_playbook](https://github.com/LeoJung617/project_playbook) 양식으로 쓰는 규칙 | project_playbook을 쓸 때 |
| [AGENT_SETUP.md](AGENT_SETUP.md) | 에이전트가 내 저장소에 이 규칙을 까는 절차 | 에이전트 |

커스텀 규칙은 필요한 것만 골라 쓰고, 다른 저장소나 서비스를 쓰면 원천 규칙 6장의 양식대로 새로 만듭니다.
비공개로 두고 싶은 커스텀 규칙은 여기에 올리지 않고 내 저장소의 `_rules/`에만 둡니다.

## 시작하기

쓰는 에이전트에게 이렇게 말합니다.

```
https://github.com/LeoJung617/storage_rules 의 AGENT_SETUP.md를 읽고, 내 저장소에 규칙을 세팅해 줘.
```

직접 하려면 내 저장소에 `_rules/` 폴더를 만들고, `CORE_RULES.md`와 필요한 커스텀 규칙을 한 폴더에 함께 넣으면 됩니다.

그리고 쓰는 에이전트마다 늘 읽히는 지침에 아래 한 줄을 넣습니다. 이 줄이 없으면 에이전트가 규칙이 있는 줄 모르고 일할 수 있습니다.

```
이 저장소의 파일을 만들거나 고치거나 옮기기 전에 _rules/CORE_RULES.md를 끝까지 읽고 따른다.
```

## 규칙을 고칠 때

- **원본은 이 저장소이고, 내 저장소의 `_rules/`는 그대로 복사한 사본입니다.** 여기서 먼저 고치고 사본에 옮깁니다. 여기에 있는 파일은 두 곳이 글자 하나까지 같아야 합니다.
- 특정 저장소나 서비스 이름이 필요한 내용은 원천 규칙이 아니라 `custom/`에 씁니다.
- 원천 규칙은 사람이 정한 것만 바꿉니다. 고친 내용은 그 문서 맨 끝 `## Changes`에 남기고, 판 번호는 원천 규칙 7장을 따릅니다.
- 이 저장소에는 규칙만 둡니다. 실제 문서, 개인정보, 키는 올리지 않습니다.

## 라이선스

[MIT](LICENSE). 누구나 자유롭게 쓰고 고치고 나눌 수 있습니다.
