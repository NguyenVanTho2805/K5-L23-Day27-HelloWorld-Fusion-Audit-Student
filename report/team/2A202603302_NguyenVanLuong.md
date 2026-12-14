# Bao cao ca nhan — Nguyen Van Luong - 2A202603302

## 1. Thong tin thanh vien

- Ho ten: Nguyen Van Luong
- MSSV: 2A202603302
- Email: luong.nv@student.vinai.edu.vn
- Bi danh va vai tro trong nhom: P3 — Truong nhat ky (audit_log.csv, giu quy 30 luot)

## 2. Phan viec phu trach va dong gop cu the

- Nguong da de xuat va con so lam can cu: De xuat calib_min_frames = 3 vi khi xem track_health, calib_step tren seq01 cam03 xuat hien lien tuc tu frame 8 den frame 19 (12 frame); dat 3 de bat som nhung van loc duoc nhieu ngau nhien 1-2 frame.
- Mot co da xem tren CVAT: seq03 / frame 7 / track_002 / cam01: co yaw_flip max_yaw_jump=180 deg — dung, cuboid bi lat huong 180 do tu frame 6; loi nguoi gan nhan.
- Mot lan doi y khi thay so lieu moi: Ban dau nghi seq03 cam05 moving_only co the la calib, nhung khi xem xe do chi 1.8 px va xe chay 20.5 px (gap 18.7 px) => lech chi anh huong xe chay -> doi sang nhan dinh dong bo thoi gian.
- Dau hieu tin nhat de phan biet calibration va dong bo: Xe do la nhan chung tot nhat. Neu xe do lech thi la calib (cam bien sai); neu xe do khop ma xe chay lech thi la sync (timestamp lech).

## 3. Bang chung

- Cac dong da ghi / phu trach trong `ket-qua/`: audit_log.csv (toan bo 15 dong, giu quy 30 luot), check_report.md (ho tro ghi so px xe do va xe chay).

## 4. Exit ticket (3 cau)

1. **Xe do khop anh nhung xe chay lech 10 px. Loi nhieu kha nang o dau, ma nguyen nhan gi?**
   - Tra loi: Loi dong bo thoi gian (time sync). Xe do dung yen nen hinh chieu luon khop du timestamp lech. Xe chay di chuyen lien tuc nen khi camera va LiDAR khong quet dong thoi, vi tri xe trong 2 nguon khong trung nhau, gay lech 10 px. Ma nguyen nhan: SNS (lech dong bo thuoc ve cam bien) hoac PRC (quy trinh xu ly timestamp).

2. **Vi sao phai khoa nguong truoc khi chay sequence 05?**
   - Tra loi: De kiem tra tinh tong quat hoa cua bo nguong. Neu duoc chinh nguong sau khi thay ket qua sequence 05, nhom se vo tinh toi uu cho du lieu kiem tra (overfitting), lam mat y nghia cua viec danh gia doc lap. Khoa nguong dam bao nguong da chon tu sequence 01-04 duoc ap dung nhu-la (as-is) len sequence 05.

3. **Co `implied_speed` bao 80 m/s o mot xe con. Hai nguyen nhan co the, va mot luot mo anh de phan biet.**
   - Tra loi: (1) ID switch: 2 doi tuong khac nhau bi gan cung 1 track_id, khoang cach giua 2 vi tri lon tao toc do ao. (2) Cuboid bi dat sai vi tri trong 1-2 frame do loi annotation. Mo anh tai frame bao implied_speed: neu cuboid nam tren 2 doi tuong hoan toan khac nhau o 2 vi tri xa nhau thi la ID switch; neu cuboid van tren cung doi tuong nhung bi nhay vi tri nho thi la loi annotation.
