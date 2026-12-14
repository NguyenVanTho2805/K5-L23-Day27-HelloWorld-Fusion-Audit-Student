# Quyet dinh ban giao - Day 27

| Sequence | Don vi (camera/track/doan) | Quyet dinh | Con so lam bang chung | Dieu kien |
| --- | --- | --- | --- | --- |
| sequence_01 | cam01, cam05 | Release | cam01 residual 2.1 px, cam05 residual 2.8 px; size_drift track_003 la loi gan nhan cuc bo, khong anh huong calib | |
| sequence_01 | cam03 tu frame 8 | Rework | calib_step 1.10 deg; xe do lech 15.9 px, xe chay lech 14.4 px; gap chi -1.4 px => calib khong phai sync; anh huong toan bo cam03 tu frame 8 | Can calib lai cam03; sau khi calib lai, chay fusion_checks_l2.py kiem tra residual < 0.5 deg roi moi Release |
| sequence_02 | cam01, cam03, cam05 (toan bo) | Release | Khong co co nao; sequence sach hoan toan | |
| sequence_03 | cam01, cam03 | Release | cam01: yaw_flip track_002 va ID switch track_006 — loi gan nhan cuc bo; cam03: ID switch track_004 — loi cuc bo; khong co loi calib hay sync | |
| sequence_03 | cam05 | Rework | moving_only: xe do 1.8 px, xe chay 20.5 px, gap 18.7 px; track_010 (nhanh nhat) lech 79.8 px; sync lech ro rang | Can fix dong bo timestamp cam05; sau khi fix, chay lai kiem tra moving-static gap < 6 px roi moi Release |
| sequence_04 | cam01, cam03, cam05 (toan bo) | Release | size_plausible track_005 (l=9.50 m) va no_support track_090 (ghost box) — loi gan nhan, khong anh huong calib/sync; cam01 residual 4.1 px, cam03 1.8 px, cam05 2.0 px | |
| sequence_05 | cam01 tu frame 12 | Hold | calib_step 0.75 deg tu frame 12-19; track_001 lech 11.6 px; can xac dinh pham vi anh huong | Kiem residual cam01 frame 0-11 (truoc lech) va so sanh; neu frame 0-11 OK thi Release frame 0-11, Rework frame 12+; neu lech ca sequence thi Rework toan bo cam01 |
| sequence_05 | cam03, cam05 | Release | cam03: ID switch track_003 — loi cuc bo; cam05: ID switch track_008 — loi cuc bo; khong co loi calib hay sync | |

Ma nguyen nhan: `LBL` (nguoi gan nhan; box ma chap nhan ca `MDL`), `MDL` (mo hinh tien gan nhan / box ma), `SNS` (cam bien/calib; dong bo chap nhan ca `PRC`), `PRC` (quy trinh/xu ly du lieu; dong bo chap nhan ca `SNS`).
Hold: ghi ro can kiem gi them.
