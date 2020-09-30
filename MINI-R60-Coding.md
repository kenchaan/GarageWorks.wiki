# backup
### ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292552/FSW_PSW.TRC.txt)
### CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292540/FSW_PSW.TRC.txt)
### FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292117/FSW_PSW.TRC.txt)
### IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292565/FSW_PSW.TRC.txt)
### KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292569/FSW_PSW.TRC.txt)
### SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292572/FSW_PSW.TRC.txt)

# results

- car-auto_repair : https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- northamericanmotoring : https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

## ABG

### SBR_FAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | シートベルト警告（運転席） |  
northamericanmotoring | シートベルト警告（運転席） | nicht_aktiv : 無効

### SBR_BEIFAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | シートベルト警告（助手席） |  
northamericanmotoring | シートベルト警告（助手席） | nicht_aktiv : 無効

### CC_GURTWARNUNG : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | 起動時シートベルト警告 |  

## CAS

### KOMFORTSCHLIESSUNG_FB : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ロック長押しでウィンドウクローズ機能 | nicht_aktiv : 無効<br>aktiv : 有効
northamericanmotoring | ロック長押しでウィンドウクローズ機能 | aktiv : 有効

### ER_KEYOUT_AUTOVR : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | キー抜去でロック解除機能 | aktiv : 有効
northamericanmotoring | キー抜去でロック解除機能 | aktiv : 有効

### FH_ABSCHALTKRITERIUM : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | IGNオフ後1分間ウィンドウ操作有効 | 
northamericanmotoring | ドア開けても1分間ウィンドウ停止しない | aktiv :有効

### SONDERTASTE_PANIKALARM : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | リモコントランクボタン長押し | panikalarm : アラーム

## FRM（バルブチェック系）

### KALTUE_AL_M1_6_M2_38 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ロービーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ロービーム（コールド） | nicht_aktiv : 無効

### WARMUE_AL_M1_6_M2_38 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ロービーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ロービーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_FL_M2_6_M1_04 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ハイビーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ハイビーム（コールド） | nicht_aktiv : 無効

### WARMUE_FL_M2_6_M1_4 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ハイビーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
northamericanmotoring | ハイビーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_BFD_M1_5_M1_37 : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
northamericanmotoring | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_BL_M2_43_M2_9 : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ブレーキ灯＆ウィンカー（コールド） | nicht_aktiv : 無効

### KALTUE_BLM_M1_40
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### KALTUE_SML_M2_8_M2_32
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### KALTUE_RFS_L_M2_47
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### KALTUE_RFS_R_M1_9
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_BFD_M1_5_M1_37
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_BL_M2_43_M2_9
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_BLM_M1_40
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_SML_M2_8_M2_32
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_RFS_L_M2_47
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_RFS_R_M1_9
  - [northamericanmotoring
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

### KALTUE_KZL_M2_49
  - [car-auto-repair
    - ナンバー灯（コールド）
      - aktiv : 有効 :heavy_check_mark:
      - nicht_aktiv : 無効
  - [northamericanmotoring
    - ナンバー灯（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_KZL_M2_49
  - [car-auto-repair
    - ナンバー灯（ウォーム）
      - aktiv : 有効 :heavy_check_mark:
      - nicht_aktiv : 無効
  - [northamericanmotoring
    - ナンバー灯（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

### KALTUE_RFS_R_M1_9
  - [car-auto-repair
    - 後退灯（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_RFS_R_M1_9
  - [car-auto-repair
    - 後退灯（ウォーム）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:

### KALTUE_NSW_M2_37_M1_3_C33
  - [northamericanmotoring
    - フォグランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_NSW_M2_37_M1_3_C33
  - [northamericanmotoring
    - フォグランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

### KALTUE_NSL_L_M2_51
  - [car-auto-repair
    - リアフォグ（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring
    - リアフォグ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
### KALTUE_NSL_R_M1_10
  - [northamericanmotoring
    - リアフォグ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_NSL_L_M2_51
  - [car-auto-repair
    - リアフォグ（ウォーム）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring
    - リアフォグ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_NSL_R_M1_10
  - [northamericanmotoring
    - リアフォグ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

### KALTUE_FRA_H_M2_45_M1_12
  - [northamericanmotoring
    - カーテシランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### KALTUE_FRA_V_M1_13_M2_40
  - [northamericanmotoring
    - カーテシランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### KALTUE_FRA_Z_M1_11_M2_44
  - [northamericanmotoring
    - カーテシランプ（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_FRA_H_M2_45_M1_12
  - [northamericanmotoring
    - カーテシランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_FRA_V_M1_13_M2_40
  - [northamericanmotoring
    - カーテシランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_FRA_Z_M1_11_M2_44
  - [northamericanmotoring
    - カーテシランプ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

### KALTUE_TFL_M1_1_M1_33
  - [northamericanmotoring
    - DRL（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_TFL_M2_1_M2_33
  - [northamericanmotoring
    - DRL（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

### KALTUE_SL_1_M1_14_M2_41
  - [northamericanmotoring
    - Corner Lights？（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### KALTUE_SL_2_M1_16_M1_18
  - [northamericanmotoring
    - Corner Lights？（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_SL_1_M1_14_M2_41
  - [northamericanmotoring
    - Corner Lights？（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### WARMUE_SL_2_M1_16_M1_18
  - [northamericanmotoring
    - Corner Lights？（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

### KALTUE_IB_M1_35
  - [northamericanmotoring
    - 不明（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
### WARMUE_IB_M1_35
  - [northamericanmotoring
    - 不明（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

## FRM（ウェルカムライト系）

### WL_FL
  - [northamericanmotoring
    - ウェルカムライト（ハイビーム）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_AL
  - [northamericanmotoring
    - ウェルカムライト（ロービーム）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_NSL
  - [northamericanmotoring
    - ウェルカムライト（リアフォグ）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_BLK_H
  - [northamericanmotoring
    - ウェルカムライト（リアウィンカー）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_BLK_V
  - [northamericanmotoring
    - ウェルカムライト（フロントウィンカー）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_POL
  - [northamericanmotoring
    - ウェルカムライト（Corner Light）
      - soft_einschalten : 有効 :heavy_check_mark:
### WL_KZL
  - [northamericanmotoring
    - ウェルカムライト（ナンバー灯）
      - soft_einschalten : 有効 :heavy_check_mark:
### 
  - [northamericanmotoring
    - ウェルカムライト（）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_NSW
  - [northamericanmotoring
    - ウェルカムライト（フロントフォグ）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
### WL_SL_2
  - [northamericanmotoring
    - ウェルカムライト（ポジション2？）
      - soft_einschalten : 有効
      - hart_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:


## FRM（その他）

### TUERAUF_STOP_MAUT
  - [car-auto-repair
    - ウィンドウオープン時のオードウィンドウ動作
      - aktiv : 自動停止 :heavy_check_mark:
      - nicht_aktiv : 停止しない
  - [northamericanmotoring
    - ウィンドウオープン時のオードウィンドウ動作
      - nicht_aktiv : 停止しない
### DOPPELBLINKIMPULS_WARNBLK
  - [car-auto-repair
    - ダブルブリンクハザード
      - nicht_aktiv :heavy_check_mark:
  - [northamericanmotoring
    - ダブルブリンクハザード
      - nicht_aktiv :heavy_check_mark:
### FL_UND_NSW_NICHT_GLEICHZ
  - [car-auto-repair
    - ハイビーム時のフォグ
      - nicht_aktiv : ハイビーム点灯時もフォグON :heavy_check_mark:
  - [northamericanmotoring
    - ハイビーム時のフォグ
      - nicht_aktiv : ハイビーム点灯時もフォグON :heavy_check_mark:
### LH_UND_NSW_NICHT_GLEICHZ
  - [car-auto-repair
    - パッシング時のフォグ
      - nicht_aktiv : パッシング時もフォグON :heavy_check_mark:
  - [northamericanmotoring
    - パッシング時のフォグ
      - nicht_aktiv : パッシング時もフォグON :heavy_check_mark:
### SL_FKT_MIT_NSW
  - [northamericanmotoring
    - フォグライトスモール連動
      - aktiv : 有効
      - nicht_aktiv :heavy_check_mark:

## IHKA

### KLIMA_MIT_AUTO
  - [car-auto-repair
    - 空調AUTO時エアコン動作
      - aktiv :heavy_check_mark:

## KOMBI

### DIG_SPEED_PERMANENT
  - [car-auto-repair
    - デジタル速度表示
      - aktiv : 常に表示？ :heavy_check_mark:
  - [northamericanmotoring
    - デジタル速度表示
      - aktiv : 常に表示 :heavy_check_mark:
### BC_DIGITAL_V_KORREKTUR
  - [car-auto-repair
    - 速度表示
      - aktiv :  2-7 MPH 増し :heavy_check_mark:
      - nicht_aktiv : 正確
  - [northamericanmotoring
    - 速度表示増し
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### CC_ZUENDSCHLUESSEL
  - [car-auto-repair
    - ドアオープン警告
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring
    - ドアオープン警告
      - nicht_aktiv : 無効 :heavy_check_mark:
### CC_TEMPERATURWARNUNG
  - [car-auto-repair
    - 凍結警告
      - nicht_aktiv : 無効 :heavy_check_mark:

## SPEG

### MSA_TASTER_MEM_FUNKT
  - [car-auto-repair
    - アイドリングストップ状態記憶
      - aktiv : 記憶する
      - nicht_aktiv :heavy_check_mark:
### FH_TIPP_AUF_BFTH
  - [northamericanmotoring
    - ワンタッチウィンドウクローズ(運転席/助手席)
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### FH_TIPP_AUF_FATH
  - [northamericanmotoring
    - ワンタッチウィンドウクローズ(運転席/助手席)
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
### DWA_VERBAUT
  - [northamericanmotoring
    - アラームシステム
      - aktiv : 有効 :heavy_check_mark:
