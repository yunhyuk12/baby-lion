# API 명세서

## 1. 전체 다짐 목록 조회

| 항목 | 내용 |
|------|------|
| URL | GET /api/guestbooks |
| Request | 없음 |
| Response | `[{ id, nickname, content, createdAt }, ...]` |

## 2. 다짐 등록

| 항목 | 내용 |
|------|------|
| URL | POST /api/guestbooks |
| Request | `{ nickname, content }` |
| Response | `{ id, nickname, content, createdAt }` |
