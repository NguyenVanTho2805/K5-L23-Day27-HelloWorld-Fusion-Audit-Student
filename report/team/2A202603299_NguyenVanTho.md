# Bao cao ca nhan — Nguyen Van Tho - 2A202603299

## 1. Thong tin thanh vien

- Ho ten: Nguyen Van Tho
- MSSV: 2A202603299
- Email: tho.nv@student.vinai.edu.vn
- Bi danh va vai tro trong nhom: P1 — Truong guideline (chot nguong thresholds.yaml, ghi ly do tu phan bo)

## 2. Phan viec phu trach va dong gop cu the

- Nguong da de xuat va con so lam can cu: De xuat size_cv = 0.05 vi 38/41 track co size_cv = 0.0, track bat thuong (seq01 track_003) dat 0.1111; nguong 0.05 tach ro. De xuat moving_px = 6.0 vi residual binh thuong 1.4-4.8 px tren 40 track, diem cat tren P95.
- Mot co da xem tren CVAT: seq01 / frame 10 / track_003 / cam01: co size_drift 25% — dung, vi l thay doi tu frame 10+ tren track_003 (size_cv = 0.1111).
- Mot lan doi y khi thay so lieu moi: Ban dau nghi seq01 cam03 co the la dong bo, nhung khi so sanh xe do (15.9 px) va xe chay (14.4 px) thay gap chi -1.4 px => doi sang calib (lech co dinh khong phu thuoc toc do).
- Dau hieu tin nhat de phan biet calibration va dong bo: Xe do — neu xe do cung lech thi la calib (lech co dinh khong phu thuoc toc do); neu xe do khop ma chi xe chay lech thi la dong bo (lech tang theo toc do).

## 3. Bang chung

- Cac dong da ghi / phu trach trong `ket-qua/`: thresholds.yaml (toan bo 6 nguong voi ly do), check_report.md (phan phan biet calib vs sync), flags_holdout.csv (xac nhan co seq05 cam01), audit_log.csv (dong 12-16: kiem tra holdout seq05).

## 4. Exit ticket (3 cau)

1. **Xe do khop anh nhung xe chay lech 10 px. Loi nhieu kha nang o dau, ma nguyen nhan gi?**
   - Tra loi: Loi dong bo thoi gian (time synchronization). Xe do dung yen nen du timestamp lech, hinh chieu van khop. Xe chay di chuyen nen khi timestamp lech, vi tri cuboid va anh camera khong cung thoi diem, gay ra do lech tang theo toc do. Ma nguyen nhan: SNS (cam bien/dong bo) hoac PRC (quy trinh xu ly du lieu).

2. **Vi sao phai khoa nguong truoc khi chay sequence 05?**
   - Tra loi: De dam bao tinh khach quan cua phep kiem dinh. Neu duoc phep chinh nguong sau khi thay ket qua sequence 05, nhom co the tinh chinh de dat ket qua tot hon (overfitting). Khoa nguong truoc buoc nhom phai cam ket voi nguong da chon dua tren sequence 01-04, roi kiem tra xem nguong do co tong quat hoa tot tren du lieu moi (sequence 05) hay khong.

3. **Co `implied_speed` bao 80 m/s o mot xe con. Hai nguyen nhan co the, va mot luot mo anh de phan biet.**
   - Tra loi: Hai nguyen nhan co the: (1) ID switch — hai vat the khac nhau bi gan cung track_id, cuboid nhay tu vi tri nay sang vi tri khac tao toc do ao; (2) Box sai vi tri — cuboid bi dat sai toa do trong 1-2 frame do loi gan nhan. Mo anh tai frame co implied_speed cao: neu cuboid o frame truoc va frame sau nam tren 2 vat the khac nhau (vi du 2 xe khac mau/vi tri xa nhau) thi la ID switch; neu cuboid van nam tren cung vat the nhung bi dich vi tri thi la box sai.
