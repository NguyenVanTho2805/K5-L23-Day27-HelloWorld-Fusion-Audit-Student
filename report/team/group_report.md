# Bao cao nhom - Day 27

## 1. Thong tin nhom

- Ten nhom: N05
- Nhanh thuc hien: A
- Danh sach thanh vien, MSSV va phan cong vai: xem [TEAM.md](../../TEAM.md)

## 2. Tom tat nguong va ket qua kiem dinh

- Bang nguong da khoa tai tag `lock-d27`: xem `ket-qua/thresholds.yaml`
- Bang dung/sai bo kiem tra va tach calibration vs dong bo: xem `ket-qua/check_report.md`
- Quy luot mo anh da dung: 15 / 30 luot (chi tiet trong `ket-qua/audit_log.csv`)

Cac nguong chinh da chot:
- `calib_min_frames: 3` — 20 frame/seq, calib lech se xuat hien lien tuc; 3 frame loc nhieu ngau nhien
- `moving_px: 6.0` — residual pho bien 1.4-4.8 px (40 track); diem cat P95+ cua track binh thuong
- `size_cv: 0.05` — 38/41 track co size_cv = 0.0; seq01 track_003 dat 0.1111; 0.05 tach ro
- `yaw_jump_deg: 120` — hau het track yaw_jump = 0.0; seq03 track_002 dat 180 deg; 120 bat flip
- `v_max_car_ms: 50` — track nhanh nhat 13.36 m/s; 50 m/s la gioi han vat ly xe con
- `no_support_frames: 3` — seq04 track_090 chi 8 frame, khong co diem LiDAR; 3 frame de bat ghost

Tong hop precision cac luat (8 co, 8 dung, 0 sai):
- calib_step: 1/1
- moving_only: 1/1
- size_plausible: 1/1
- size_drift: 1/1
- yaw_flip: 1/1
- implied_speed: 2/2
- no_support: 1/1

Phan biet calibration va dong bo:

**Seq01 cam03 — CALIBRATION (SNS):** Xe do track_001 lech 15.9 px, xe chay track_008 lech 14.4 px; gap moving-static chi -1.4 px; ca hai lech tuong tu => calib (lech co dinh). Cam01 (2.1 px) va cam05 (2.8 px) OK.

**Seq03 cam05 — DONG BO (SNS/PRC):** Xe do 1.8 px, xe chay 20.5 px; gap 18.7 px; track_010 (nhanh nhat) lech 79.8 px. Xe do khop nhung xe chay lech tang theo toc do => dong bo thoi gian.

## 3. Ket qua sequence kiem tra (sequence 05)

Tom tat co phat hien trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

- calib_step cam01 frame 12-19: 0.75 deg — calib lech tren cam01 nua cuoi sequence. Track_001 lech 11.6 px. Parked-moving gap = -0.1 px => calib khong phai sync. Verdict: Hold (can xac dinh pham vi anh huong).
- implied_speed track_003 frame 14-15: 95 m/s — xe do (speed 0.66 m/s) nhay xa tai frame 14-15; ID switch. Verdict: Release (loi gan nhan cuc bo, ma LBL).
- implied_speed track_008 frame 14-15: 91 m/s — xe chay (speed 6.18 m/s) nhay xa tai frame 14-15; ID switch. Verdict: Release (loi gan nhan cuc bo, ma LBL).

Nguong da khoa tu truoc khi chay sequence 05, khong chinh nguong.

## 4. Quyet dinh ban giao va dieu kien

Tong hop quyet dinh theo don vi nho nhat (chi tiet trong `ket-qua/qc6.csv` va `ket-qua/decision.md`):

- **Release**: seq01 cam01+cam05, seq02 (toan bo), seq03 cam01+cam03, seq04 (toan bo), seq05 cam03+cam05
- **Rework**: seq01 cam03 tu frame 8 (calib 1.10 deg), seq03 cam05 (sync gap 18.7 px)
- **Hold**: seq05 cam01 tu frame 12 (calib 0.75 deg, can kiem them)

Dieu kien mo Hold:
- seq05 cam01: kiem residual frame 0-11; neu < 0.5 deg thi Release frame 0-11; frame 12+ can calib lai

## 5. Tong hop dong gop va phan nang cao (neu co)

- Chi tiet dong gop ca nhan va Exit ticket nam trong tung tep `report/team/<MSSV>_<HoTen>.md`.
- Nhom khong lam phan cong diem Xuong tinh nang CVAT.
