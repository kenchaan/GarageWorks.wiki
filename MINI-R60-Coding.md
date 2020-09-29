## backup
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292552/FSW_PSW.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292540/FSW_PSW.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292117/FSW_PSW.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292565/FSW_PSW.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292569/FSW_PSW.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292572/FSW_PSW.TRC.txt)

## result
### ABG

- シートベルト警告（運転席）
  - [SBR_FAHRER](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :heavy_check_mark:

- シートベルト警告（助手席）
  - [SBR_BEIFAHRER](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :heavy_check_mark:
- 起動時シートベルト警告
  - [CC_GURTWARNUNG](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :heavy_check_mark:

### CAS

- ロック長押しでウィンドウクローズ機能
  - [KOMFORTSCHLIESSUNG_FB](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - nicht_aktiv : 無効
    - aktiv : 有効 :heavy_check_mark:
- キー抜去でロック解除機能
  - [ER_KEYOUT_AUTOVR](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効 :heavy_check_mark:
- IGNオフ後1分間ウィンドウ操作有効
  - [FH_ABSCHALTKRITERIUM](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :heavy_check_mark:

### FRM

- ウィンドウオープン時のオードウィンドウ動作
  - [TUERAUF_STOP_MAUT](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 自動停止 :heavy_check_mark:
    - nicht_aktiv : 停止しない
- ダブルブリンクハザード
  - [DOPPELBLINKIMPULS_WARNBLK](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - nicht_aktiv :heavy_check_mark:
- ハイビーム時のフォグ
  - [FL_UND_NSW_NICHT_GLEICHZ](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - nicht_aktiv : ハイビーム点灯時もフォグON :heavy_check_mark:
- パッシング時のフォグ
  - [LH_UND_NSW_NICHT_GLEICHZ](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - nicht_aktiv : パッシング時もフォグON :heavy_check_mark:

#### FRM（バルブチェック）

- バルブチェック（コールド）（Lo）
  - [KALTUE_AL_M1_6_M2_38](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（コールド）（Hi）
  - [KALTUE_FL_M2_6_M1_04](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（コールド）（ナンバー灯）
  - [KALTUE_KZL_M2_49](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効 :heavy_check_mark:
    - nicht_aktiv : 無効
- バルブチェック（コールド）（バック）
  - [KALTUE_RFS_R_M1_9](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（コールド）（リアフォグ）
  - [KALTUE_NSL_L_M2_51](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（ウォーム）（Lo）
  - [WARMUE_AL_M1_6_M2_38](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効 :heavy_check_mark:
    - nicht_aktiv : 無効
- バルブチェック（ウォーム）（Hi）
  - [WARMUE_FL_M2_6_M1_4](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（ウォーム）（ナンバー灯）
  - [WARMUE_KZL_M2_49](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効 :heavy_check_mark:
    - nicht_aktiv : 無効
- バルブチェック（ウォーム）（バック）
  - [WARMUE_RFS_R_M1_9](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- バルブチェック（ウォーム）（リアフォグ）
  - [WARMUE_NSL_L_M2_51](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:

### IHKA

- 空調AUTO時エアコン動作
  - [KLIMA_MIT_AUTO](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :heavy_check_mark:

### KOMBI

- デジタル速度表示
  - [DIG_SPEED_PERMANENT](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 常に表示？ :heavy_check_mark:
- 速度表示
  - [BC_DIGITAL_V_KORREKTUR](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv :  2-7 MPH 増し :heavy_check_mark:
    - nicht_aktiv : 正確
- ドアオープン警告
  - [CC_ZUENDSCHLUESSEL](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 有効
    - nicht_aktiv : 無効 :heavy_check_mark:
- 凍結警告
  - [CC_TEMPERATURWARNUNG](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - nicht_aktiv : 無効 :heavy_check_mark:

### SPEG

- アイドリングストップ状態記憶
  - [MSA_TASTER_MEM_FUNKT](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - aktiv : 記憶する
    - nicht_aktiv :heavy_check_mark: