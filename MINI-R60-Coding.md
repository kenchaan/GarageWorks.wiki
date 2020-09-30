# backup
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292552/FSW_PSW.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292540/FSW_PSW.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292117/FSW_PSW.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292565/FSW_PSW.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292569/FSW_PSW.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292572/FSW_PSW.TRC.txt)

# results

- car-auto-repair : https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- northamericanmotoring : https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

## ABG

### SBR_FAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | シートベルト警告（運転席） |  
northamericanmotoring | シートベルト警告（運転席） | nicht_aktiv : 無効

### SBR_BEIFAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | シートベルト警告（助手席） |  
northamericanmotoring | シートベルト警告（助手席） | nicht_aktiv : 無効

### CC_GURTWARNUNG : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 起動時シートベルト警告 |  

## CAS

### KOMFORTSCHLIESSUNG_FB : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ロック長押しでウィンドウクローズ機能 | nicht_aktiv : 無効<br>aktiv : 有効
northamericanmotoring | ロック長押しでウィンドウクローズ機能 | aktiv : 有効

### ER_KEYOUT_AUTOVR : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | キー抜去でロック解除機能 | aktiv : 有効
northamericanmotoring | キー抜去でロック解除機能 | aktiv : 有効

### FH_ABSCHALTKRITERIUM : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | IGNオフ後1分間ウィンドウ操作有効 | 
northamericanmotoring | ドア開けても1分間ウィンドウ停止しない | aktiv :有効

### SONDERTASTE_PANIKALARM : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | リモコントランクボタン長押し | panikalarm : アラーム

## FRM（バルブチェック系）

### KALTUE_AL_M1_6_M2_38 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ロービーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ロービーム（コールド） | nicht_aktiv : 無効

### WARMUE_AL_M1_6_M2_38 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ロービーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ロービーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_FL_M2_6_M1_04 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ハイビーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ハイビーム（コールド） | nicht_aktiv : 無効

### WARMUE_FL_M2_6_M1_4 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ハイビーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ハイビーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_BFD_M1_5_M1_37 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_BL_M2_43_M2_9 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_BLM_M1_40 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_SML_M2_8_M2_32 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_RFS_L_M2_47 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_RFS_R_M1_9 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BFD_M1_5_M1_37 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### WARMUE_BL_M2_43_M2_9 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### WARMUE_BLM_M1_40 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### WARMUE_SML_M2_8_M2_32 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair |  | 
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### WARMUE_RFS_L_M2_47 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### WARMUE_RFS_R_M1_9 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_KZL_M2_49 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ナンバー灯（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ナンバー灯（コールド） | nicht_aktiv : 無効

### WARMUE_KZL_M2_49 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ナンバー灯（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ナンバー灯（ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_R_M1_9 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 後退灯（コールド） | aktiv : 有効<br>nicht_aktiv : 無効

### WARMUE_RFS_R_M1_9nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 後退灯（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効

### KALTUE_NSW_M2_37_M1_3_C33 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | フォグランプ（コールド） | nicht_aktiv : 無効

### WARMUE_NSW_M2_37_M1_3_C33 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | フォグランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSL_L_M2_51 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | リアフォグ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | リアフォグ（コールド） | nicht_aktiv : 無効

### KALTUE_NSL_R_M1_10 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | リアフォグ（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_L_M2_51 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | リアフォグ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | リアフォグ（ウォーム） | nicht_aktiv : 無効

### WARMUE_NSL_R_M1_10 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | リアフォグ（ウォーム） | nicht_aktiv : 無効

### KALTUE_FRA_H_M2_45_M1_12 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（コールド） | nicht_aktiv : 無効

### KALTUE_FRA_V_M1_13_M2_40 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（コールド） | nicht_aktiv : 無効

### KALTUE_FRA_Z_M1_11_M2_44 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（コールド） | nicht_aktiv :heavy_check_mark:

### WARMUE_FRA_H_M2_45_M1_12 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### WARMUE_FRA_V_M1_13_M2_40 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### WARMUE_FRA_Z_M1_11_M2_44 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_TFL_M1_1_M1_33 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | DRL（コールド） | nicht_aktiv :heavy_check_mark:

### WARMUE_TFL_M2_1_M2_33 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | DRL（ウォーム） | 

### KALTUE_SL_1_M1_14_M2_41 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | Corner Lights？（コールド） | nicht_aktiv : 無効

### KALTUE_SL_2_M1_16_M1_18 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | Corner Lights？（コールド） | nicht_aktiv : 無効

### WARMUE_SL_1_M1_14_M2_41 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | Corner Lights？（ウォーム） | nicht_aktiv : 無効

### WARMUE_SL_2_M1_16_M1_18 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | Corner Lights？（ウォーム） | nicht_aktiv : 無効

### KALTUE_IB_M1_35 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | 不明（コールド） | nicht_aktiv : 無効

### WARMUE_IB_M1_35 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | 不明（ウォーム） | nicht_aktiv : 無効

## FRM（ウェルカムライト系）

### WL_FL : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（ハイビーム） | soft_einschalten : 有効

### WL_AL : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（ロービーム） | soft_einschalten : 有効

### WL_NSW : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（フロントフォグ） | soft_einschalten : 有効

### WL_NSL : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（リアフォグ） | soft_einschalten : 有効

### WL_BLK_V : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（フロントウィンカー） | soft_einschalten : 有効

### WL_BLK_H : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（リアウィンカー） | soft_einschalten : 有効

### WL_POL : soft_einschalten :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（Corner Light） | soft_einschalten : 有効

### WL_KZL : soft_einschalten :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（ナンバー灯） | soft_einschalten : 有効

### WL_SL_2 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ウェルカムライト（ポジション2？） | soft_einschalten : 有効<br>hart_einschalten : 有効

## FRM（その他）

### TUERAUF_STOP_MAUT : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ウィンドウオープン時のオードウィンドウ動作 | aktiv : 自動停止<br>nicht_aktiv : 停止しない
northamericanmotoring | ウィンドウオープン時のオードウィンドウ動作 | nicht_aktiv : 停止しない

### DOPPELBLINKIMPULS_WARNBLK : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ダブルブリンクハザード | 
northamericanmotoring | ダブルブリンクハザード | 

### FL_UND_NSW_NICHT_GLEICHZ : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON
northamericanmotoring | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON

### LH_UND_NSW_NICHT_GLEICHZ : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON
northamericanmotoring | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON

### SL_FKT_MIT_NSW : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | フォグライトスモール連動 | aktiv : 有効
northamericanmotoring | フォグライトスモール連動 | aktiv : 有効

## IHKA

### KLIMA_MIT_AUTO : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 空調AUTO時エアコン動作有無 | 

## KOMBI

### DIG_SPEED_PERMANENT : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | デジタル速度表示 | aktiv : 常に表示？
northamericanmotoring | デジタル速度表示 | aktiv : 常に表示

### BC_DIGITAL_V_KORREKTUR : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 速度表示 | aktiv : 2-7 MPH 増し<br>nicht_aktiv : 正確
northamericanmotoring | 速度表示増し | nicht_aktiv : 無効

### CC_ZUENDSCHLUESSEL : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | ドアオープン警告 | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ドアオープン警告 | nicht_aktiv : 無効

### CC_TEMPERATURWARNUNG : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | 凍結警告 | nicht_aktiv : 無効

## SPEG

### MSA_TASTER_MEM_FUNKT : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto-repair | アイドリングストップ状態記憶 | aktiv : 記憶する

### FH_TIPP_AUF_BFTH : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ワンタッチウィンドウクローズ(運転席/助手席) | nicht_aktiv : 無効

### FH_TIPP_AUF_FATH : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ワンタッチウィンドウクローズ(運転席/助手席) | nicht_aktiv : 無効

### DWA_VERBAUT : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | アラームシステム | aktiv : 有効

