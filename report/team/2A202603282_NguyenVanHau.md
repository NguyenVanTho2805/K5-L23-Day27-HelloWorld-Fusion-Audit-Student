# Bao cao ca nhan — Nguyen Van Hau - 2A202603282

## 1. Thong tin thanh vien

- Ho ten: Nguyen Van Hau
- MSSV: 2A202603282
- Email: hau.nv@student.vinai.edu.vn
- Bi danh va vai tro trong nhom: P2 — Nguoi chay lenh (labkit, fusion_checks_l2.py, giu ten tep)

## 2. Phan viec phu trach va dong gop cu the

- Nguong da de xuat va con so lam can cu: De xuat yaw_jump_deg = 120 sau khi xem phan bo: yaw jump binh thuong < 15 deg, nhung yaw flip (lat 180 deg) can bat; 120 deg la nguong hop ly vi ngoai pham vi quay vong binh thuong (< 90 deg) nhung bat duoc flip.
- Mot co da xem tren CVAT: seq04 / frame 6 / track_090 / cam01: co no_support < 10 pts — dung, track_090 chi co 8 frame va khong co diem LiDAR lien tuc; ghost box khong co vat the that.
- Mot lan doi y khi thay so lieu moi: Ban dau dat no_support_frames = 5 de giam false positive, nhung khi xem du lieu thay track_090 seq04 chi ton tai 8 frame roi mat, nen ha xuong 3 de bat duoc.
- Dau hieu tin nhat de phan biet calibration va dong bo: So sanh median residual cua xe do va xe chay tren cung camera, cung khoang frame. Neu ca hai lech tuong tu la calib; neu chi xe chay lech la sync.

## 3. Bang chung

- Cac dong da ghi / phu trach trong `ket-qua/`: flags_01.csv den flags_04.csv (chay lenh va dien checked/correct), flags_holdout.csv (chay lenh 1 lan sau lock-d27), track_health_01.csv den track_health_05.csv (chay lenh fusion_checks_l2.py --health).

## 4. Exit ticket (3 cau)

1. **Xe do khop anh nhung xe chay lech 10 px. Loi nhieu kha nang o dau, ma nguyen nhan gi?**
   - Tra loi: Loi dong bo thoi gian giua camera va LiDAR. Xe do khong di chuyen nen timestamp lech khong anh huong hinh chieu. Xe chay di chuyen lien tuc nen khi camera chup va LiDAR quet khong cung luc, vi tri xe trong anh va trong point cloud khac nhau, gay lech 10 px. Ma nguyen nhan: SNS hoac PRC.

2. **Vi sao phai khoa nguong truoc khi chay sequence 05?**
   - Tra loi: Khoa nguong truong khi chay sequence kiem tra de tranh data snooping — neu duoc phep nhin ket qua roi chinh nguong, ket qua se bi thien lech (bias). Nguong phai duoc chot dua tren sequence 01-04 (training set) va giu nguyen khi ap dung len sequence 05 (test set) de danh gia kha nang tong quat hoa.

3. **Co `implied_speed` bao 80 m/s o mot xe con. Hai nguyen nhan co the, va mot luot mo anh de phan biet.**
   - Tra loi: (1) ID switch: 2 xe khac nhau bi gan chung 1 track, tao toc do ao khi tinh khoang cach / thoi gian. (2) Loi vi tri cuboid: cuboid bi dat sai toa do do loi annotation trong 1 frame. Mo anh: xem 2 frame lien tiep co implied_speed cao — neu cuboid nam tren 2 vat the khac nhau (khac mau, khac vi tri ro rang) thi la ID switch; neu cung vat the nhung cuboid bi lech vi tri thi la loi annotation.
