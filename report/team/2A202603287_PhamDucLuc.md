# Bao cao ca nhan — Pham Duc Luc - 2A202603287

## 1. Thong tin thanh vien

- Ho ten: Pham Duc Luc
- MSSV: 2A202603287
- Email: lucpd16@student.vinai.edu.vn
- Bi danh va vai tro trong nhom: P5 — Dieu phoi (giu gio, 5 slide)

## 2. Phan viec phu trach va dong gop cu the

- Nguong da de xuat va con so lam can cu: De xuat moving_speed_ms = 1.0 vi khi xem track_health, xe do co speed 0.36-0.75 m/s, xe chay deu > 6.18 m/s; 1.0 m/s la diem tach tu nhien giua 2 nhom.
- Mot co da xem tren CVAT: seq01 / frame 12 / track_008 / cam03: co calib_step — kiem tra residual xe chay; track_008 lech 14.4 px tren cam03, tuong tu xe do (15.9 px) => xac nhan la calib.
- Mot lan doi y khi thay so lieu moi: Ban dau cho seq01 cam03 la loi dong bo thoi gian, nhung sau khi P1 chi ra xe do track_001 cung lech 15.9 px (khong chi xe chay) thi doi sang nhan dinh la calibration.
- Dau hieu tin nhat de phan biet calibration va dong bo: Nhin xe do truoc. Calibration lam ca xe do lan xe chay deu lech (lech co dinh bat ke toc do). Dong bo chi lam xe chay lech (lech ty le voi toc do), xe do van khop.

## 3. Bang chung

- Cac dong da ghi / phu trach trong `ket-qua/`: present.pdf (5 slide trinh bay), decision.md (ho tro P4 tong hop quyet dinh), audit_log.csv (dong 15-16: ho tro kiem tra holdout).

## 4. Exit ticket (3 cau)

1. **Xe do khop anh nhung xe chay lech 10 px. Loi nhieu kha nang o dau, ma nguyen nhan gi?**
   - Tra loi: Loi dong bo thoi gian (time synchronization) giua camera va LiDAR. Xe do khop vi dung yen — vi tri khong doi du timestamp lech. Xe chay lech 10 px vi khi camera va LiDAR khong quet dong thoi, xe da di chuyen mot doan giua 2 lan quet, tao ra chenh lech tuong ung voi toc do. Ma nguyen nhan: SNS (cam bien) hoac PRC (quy trinh).

2. **Vi sao phai khoa nguong truoc khi chay sequence 05?**
   - Tra loi: Khoa nguong truoc khi chay sequence kiem tra la de dam bao danh gia doc lap (independent evaluation). Neu chinh nguong sau khi thay ket qua, nhom se overfitting len sequence 05 va khong biet nguong co thuc su tot tren du lieu chua thay hay khong. Tag lock-d27 la cam ket cong khai rang nguong khong thay doi.

3. **Co `implied_speed` bao 80 m/s o mot xe con. Hai nguyen nhan co the, va mot luot mo anh de phan biet.**
   - Tra loi: Nguyen nhan 1: ID switch — 2 doi tuong khac nhau bi gan chung track_id, khoang cach giua chung chia cho thoi gian giua 2 frame tao toc do ao rat lon. Nguyen nhan 2: Loi vi tri annotation — cuboid bi dat sai toa do trong 1 frame, gay toc do ao. Mo anh frame co 80 m/s: neu cuboid o 2 frame nam tren 2 doi tuong khac biet (khac hinh dang, mau sac, vi tri xa) thi la ID switch; neu cung doi tuong nhung cuboid bi dich vi tri thi la loi annotation.
