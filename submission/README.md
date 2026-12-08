# Day 21 · DMS — Nhóm 79 (gói `day21-g03`)

## Phiên bản

CVAT 2.81.0, dms_lab 1.1.0, guideline dms-lab-v1.1

## Phân vai

| Mã | Vai |
|---|---|
| M1 | Annotator A (c1) + Annotator C (c3), data engineer / QC, reviewer c1, c3, phiếu QC, phân xử, report |
| M2 | Annotator B (c2) + annotator độc lập c1-r2, reviewer c2 |

Phân xử bất đồng c1: M1 làm (nhóm 2 người, không có người thứ ba — xem hạn chế trong `report.md`).

## Lệnh chạy lại

```sh
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# M1
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c3 --apply
# M2
python -m dms_lab create-tasks --clips c2 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# Lượt 1
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Sau review và sửa
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Đồng thuận
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Quyết định QC
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv   # mẫu trống; bản đã điền ở submission/qc/qc_form.csv
```

Từ các tệp trong bài nộp, chạy lại phần kiểm bằng `python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/after`
rồi `check`.

## Đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| M1 | Annotator A, C · Data engineer / QC | Gán c1, c3 và 2 ảnh LaPa (gán sơ bộ bằng MediaPipe trên máy, duyệt trên CVAT); gom ZIP, chạy normalize/check/compare/qc; review flag c1, c3; phân xử c1; phiếu QC và báo cáo. |
| M2 | Annotator B · Annotator độc lập · Reviewer c2 | Gán c2 và c1-r2; review và sửa lỗi c2 (state, face box, group, lông mày); commit review log. |
