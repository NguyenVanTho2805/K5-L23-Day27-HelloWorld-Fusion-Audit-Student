# Bang dung/sai cua bo kiem tra - Day 27

| Luat | Sequence | Co bao | Da xem | Dung | Sai | Precision (dung/da xem) | Ghi chu |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | seq01 | 1 | 1 | 1 | 0 | 1/1 | cam03 lech 1.10 deg tu frame 8-19; xac nhan bang xe do (track_001 lech 15.9 px) va xe chay (track_008 lech 14.4 px); gap -1.4 px => calib |
| moving_only | seq03 | 1 | 1 | 1 | 0 | 1/1 | cam05 moving-static gap 18.7 px (median); xe do 1.8 px, xe chay 20.5 px; chi xe chay lech => sync |
| size_plausible | seq04 | 1 | 1 | 1 | 0 | 1/1 | track_005 chieu dai 9.50 m vuot gioi han xe con [3.0-6.0] |
| size_drift | seq01 | 1 | 1 | 1 | 0 | 1/1 | seq01 track_003 size_cv=0.1111; l thay doi 25% tu frame 10+ |
| yaw_flip | seq03 | 1 | 1 | 1 | 0 | 1/1 | seq03 track_002 lat 180 do tu frame 6; loi gan nhan |
| implied_speed | seq03 | 2 | 2 | 2 | 0 | 2/2 | track_004 va track_006 deu 84 m/s tai frame 11-12; ca hai la xe do (speed < 1 m/s) nhay xa — ID switch |
| no_support | seq04 | 1 | 1 | 1 | 0 | 1/1 | track_090 chi 8 frame, khong co diem LiDAR; ghost box |

Sequence sach (neu co) va nguong da chinh vi no:

Sequence 02 khong co co nao — sach hoan toan. Nguong hien tai khong can chinh cho seq02. Cac nguong hoat dong tot tren ca 4 sequence: bat duoc 8 co dung, 0 false positive.

Phan biet dong bo va calibration:

**Seq01 cam03 — CALIBRATION (SNS):**
- Xe do track_001 (cam03): median 15.9 px
- Xe chay track_008 (cam03): median 14.4 px
- Gap moving-static: -1.4 px (khong dang ke)
- So sanh: cam01 xe do chi 2.1 px => chi cam03 bi lech

Ca xe do lan xe chay deu lech tuong tu (~15 px) tren cam03 => day la **calibration** (lech co dinh, khong phu thuoc toc do). Cam01 va cam05 OK (residual < 3 px). Ma nguyen nhan: SNS.

1.10 deg ~ tan(1.10°) × 1000 = 19.2 px tai tam anh (fx = 1000 px). Median residual cam03 seq01 ~ 15 px, nhat quan.

**Seq03 cam05 — DONG BO (SNS/PRC):**
- Xe do track_001 (cam05): median 1.8 px
- Xe chay track_007 (cam05): 8.0 px
- Xe chay track_010 (cam05): 79.8 px (toc do cao nhat, lech nhieu nhat)
- Median moving: 20.5 px; gap moving-static: 18.7 px
- So sanh: cam01 va cam03 OK (gap < 1 px)

Xe do khop (1.8 px) nhung xe chay lech nhieu (20.5 px), va lech tang theo toc do (track_010 nhanh nhat, lech 79.8 px) => day la **dong bo thoi gian** (timestamp lech giua camera va LiDAR tren cam05). Ma nguyen nhan: SNS hoac PRC.
