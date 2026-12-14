# Bài tập 2 — Session 06 (AIDD) — Lớp CNTT3

Thư mục nộp: `CNTT3_AIDD_Session06_InClass/starter/`

## Nội dung bài làm
- **Phần 1 — Phản biện phiên agent:** [`CNTT3_AIDD_Session06_InClass/starter/review.md`](CNTT3_AIDD_Session06_InClass/starter/review.md)
- **Phần 2 — File quy ước:** [`CNTT3_AIDD_Session06_InClass/starter/device-api/AGENTS.md`](CNTT3_AIDD_Session06_InClass/starter/device-api/AGENTS.md)
- Mã nguồn `device-api` giữ nguyên bản agent để lại (không sửa mã nguồn, không `node_modules`).

## Kết quả tự kiểm bằng `check.py` (trên máy local trước khi đẩy lên GitHub)
- `python check.py`: **22/22 mục đạt** (mã thoát `0`), gồm đầy đủ 6/6 mục Phần 1 (`review.md`), 3/3 mục kiểm repo Git (`671b810`, `60851ea` và 3 thay đổi chưa commit của agent + `AGENTS.md`), và 13/13 mục Phần 2 (`AGENTS.md`).

> **Lưu ý về thư mục ẩn `.git` của `device-api`:** Git/GitHub không cho phép lưu thư mục `.git` lồng trong một repo Git khác, nên thư mục lồng `device-api/.git` không thể đẩy trực tiếp lên GitHub. Để dựng lại đúng repo Git `device-api` kèm 2 commit gốc của Nam (`671b810`, `60851ea`) và chạy `python check.py`:
> ```bash
> cp CNTT3_AIDD_Session06_InClass/starter/device-api/AGENTS.md ./AGENTS.md.bak
> (cd CNTT3_AIDD_Session06_InClass/starter && node setup-repo.js --rebuild)
> cp ./AGENTS.md.bak CNTT3_AIDD_Session06_InClass/starter/device-api/AGENTS.md
> rm ./AGENTS.md.bak
> python check.py CNTT3_AIDD_Session06_InClass/starter
> ```
