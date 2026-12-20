# ADM-2026-B26CHKH095

## Cài đặt và chạy (Windows PowerShell)
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts\lab1_smoke.py
.\.venv\Scripts\python.exe scripts\lab1_explore.py

## Phiên bản
Python 3.11.0, Java Temurin 17.0.21.1, PySpark 3.5.10, Spark master local[2].

## Dữ liệu
Nguồn, giấy phép, ngày tạo: xem data/PROVENANCE.md (Phương án A: synthetic, 17.544 dòng, 17 cột).

## Kết quả Lab 1
(smoke test 5 nhóm x 2.000; khảo sát Bike Sharing; chi tiết trong reports/lab1/)

## Hạn chế
Dữ liệu synthetic không phải dữ liệu quan sát thực tế.

## Đóng góp
- Mã có sẵn (Starter): common.py, lab1_smoke.py, generate_data.py, requirements.txt, data/raw/hour.csv
- Tự viết / tự sửa: đọc và test code của AI, làm báo cáo
- AI hỗ trợ: code

reports\lab1\
  ADM_B26CHKH095_Lab01.pdf   (thêm sau ở bước 5)
  evidence\                  (ảnh chụp)
  figures\                   (sơ đồ KDD)
  lab1_environment_5groups.json
  lab1_environment_10groups.json
  lab1_explore_output.txt