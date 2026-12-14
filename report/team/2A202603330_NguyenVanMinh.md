# Bao cao ca nhan — Nguyen Van Minh - 2A202603330

## 1. Thong tin thanh vien

- Ho ten: Nguyen Van Minh
- MSSV: 2A202603330
- Email: minh.nv@student.vinai.edu.vn
- Bi danh va vai tro trong nhom: P4 — Truong QC (qc6.csv, kiem moi nhan dinh co mot con so)

## 2. Phan viec phu trach va dong gop cu the

- Nguong da de xuat va con so lam can cu: De xuat v_max_car_ms = 50 vi toc do xe con tren duong thanh pho thuong < 25 m/s (90 km/h); 50 m/s (180 km/h) la gioi han vat ly hop ly, vuot qua chac chan la loi du lieu.
- Mot co da xem tren CVAT: seq04 / frame 2 / track_005 / cam01: co size_plausible l=9.50 m — dung, chieu dai vuot gioi han xe con (3.0-6.0 m); loi gan nhan.
- Mot lan doi y khi thay so lieu moi: Ban dau cho seq03 track_004 va track_006 (implied_speed 84 m/s) la loi vi tri cuboid, nhung khi xem 2 frame lien tiep thay cuboid nam tren 2 vi tri xa nhau -> doi sang nhan dinh ID switch.
- Dau hieu tin nhat de phan biet calibration va dong bo: So sanh residual cua nhom xe do va nhom xe chay tren cung camera. Calibration: ca 2 nhom deu lech gan nhu nhau. Dong bo: chi nhom xe chay lech, va lech tang theo toc do.

## 3. Bang chung

- Cac dong da ghi / phu trach trong `ket-qua/`: qc6.csv (toan bo 15 dong), decision.md (tong hop quyet dinh ban giao), audit_log.csv (dong 15-16: kiem tra holdout seq05 implied_speed).

## 4. Exit ticket (3 cau)

1. **Xe do khop anh nhung xe chay lech 10 px. Loi nhieu kha nang o dau, ma nguyen nhan gi?**
   - Tra loi: Loi dong bo thoi gian giua camera va LiDAR. Xe do khong bi anh huong vi dung yen — du lech thoi gian, hinh chieu van dung. Xe chay di chuyen nen lech thoi gian tao ra lech khong gian tuong ung, cang nhanh cang lech nhieu. Ma nguyen nhan: SNS (dong bo cam bien) hoac PRC (xu ly du lieu).

2. **Vi sao phai khoa nguong truoc khi chay sequence 05?**
   - Tra loi: Day la nguyen tac co ban cua kiem dinh thong ke: nguong (hypothesis) phai duoc dat truoc khi thay du lieu kiem tra. Neu chinh sau thi ket qua khong con khach quan, tuong tu viec sua bai sau khi biet dap an. Khoa nguong tai tag lock-d27 lam bang chung rang nhom da cam ket truoc.

3. **Co `implied_speed` bao 80 m/s o mot xe con. Hai nguyen nhan co the, va mot luot mo anh de phan biet.**
   - Tra loi: (1) ID switch — 2 vat the khac nhau bi gan cung track, tao khoang cach lon giua 2 frame. (2) Loi vi tri cuboid — cuboid bi dat nhay vi tri trong 1 frame do nguoi gan nhan keo sai. Mo 1 anh tai frame co 80 m/s: neu thay cuboid tren 2 vat the khac nhau (vi du xe ben trai frame truoc, xe ben phai frame sau) thi la ID switch; neu cuboid tren cung xe nhung vi tri bi dich thi la loi annotation.
