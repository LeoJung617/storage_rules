---
id: 01MAABPXSGXSA03H9HHFVC4F4N  
created: 2026-12-20  
endorsement: ai  
core_version: 2.0  
applies_when: "folder: projects/"  

---

# 프로젝트 문서는 project_playbook으로

## 더하는 것

- 프로젝트의 단계와 문서 양식(PLAN.md, STUDY.md, DESIGN.md, PROGRESS.md)은 [project_playbook](https://github.com/LeoJung617/project_playbook)을 따른다. 설치하지 않은 에이전트는 그 저장소의 `AGENT_SETUP.md`와 `skills/playbook/stages/<단계>.md`를 읽는다.
- 프로젝트 폴더: `projects/<이름>/` 아래 `PLAN.md`, `STUDY.md`, `DESIGN.md`, `PROGRESS.md`, `drafts/`, `done/`, `assets/`.
- 프로젝트 문서의 원본은 한 곳이다. 코드가 있는 프로젝트는 저장소가 원본이고 여기에는 읽기용 사본만 둔다(본문 맨 위 `> 원본: <저장소 링크>/<폴더>. 여기서 고치지 않는다.`). 코드가 없는 프로젝트는 여기가 원본이다.
- 템플릿 머리말의 `id`를 그대로 쓰고, 원천 규칙 5-1의 나머지 칸을 더한다. 사본의 `id`는 원본과 같다.
- 코드와 그 이력은 코드 저장소에만 둔다. 여기에는 저장소·브랜치·PR 링크만.
- 글쓰기가 결과물인 프로젝트는 재료 글을 `life/`에 두고, 프로젝트 폴더에는 프로젝트 문서만 둔다.

## Changes
- 2026-12-20 | claude | create | DRIVE_RULES v1.3 3-4장·4-7장(프로젝트)을 원천 규칙에서 분리 | #72e3499cb4a3
