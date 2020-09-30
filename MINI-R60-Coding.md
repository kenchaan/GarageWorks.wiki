## backup
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292552/FSW_PSW.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292540/FSW_PSW.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292117/FSW_PSW.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292565/FSW_PSW.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292569/FSW_PSW.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5292572/FSW_PSW.TRC.txt)

## result

### ABG

#### SBR_FAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | シートベルト警告（運転席） |  
northamericanmotoring | シートベルト警告（運転席） | nicht_aktiv : 無効

#### SBR_BEIFAHRER : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | シートベルト警告（助手席） |  
northamericanmotoring | シートベルト警告（助手席） | nicht_aktiv : 無効

#### CC_GURTWARNUNG : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | 起動時シートベルト警告 |  

### CAS

#### KOMFORTSCHLIESSUNG_FB : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | ロック長押しでウィンドウクローズ機能 | nicht_aktiv : 無効<br>aktiv : 有効
northamericanmotoring | ロック長押しでウィンドウクローズ機能 | aktiv : 有効

#### ER_KEYOUT_AUTOVR : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | キー抜去でロック解除機能 | aktiv : 有効
northamericanmotoring | キー抜去でロック解除機能 | aktiv : 有効

#### FH_ABSCHALTKRITERIUM : aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair | IGNオフ後1分間ウィンドウ操作有効 | 
northamericanmotoring | ドア開けても1分間ウィンドウ停止しない | aktiv :有効

#### SONDERTASTE_PANIKALARM : nicht_aktiv :heavy_check_mark:
source | description | values
-- | -- | --
car-auto_repair |  | 
northamericanmotoring | リモコントランクボタン長押し | panikalarm : アラーム

### FRM

- TUERAUF_STOP_MAUT
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ウィンドウオープン時のオードウィンドウ動作
      - aktiv : 自動停止 :heavy_check_mark:
      - nicht_aktiv : 停止しない
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウィンドウオープン時のオードウィンドウ動作
      - nicht_aktiv : 停止しない
- DOPPELBLINKIMPULS_WARNBLK
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ダブルブリンクハザード
      - nicht_aktiv :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ダブルブリンクハザード
      - nicht_aktiv :heavy_check_mark:
- FL_UND_NSW_NICHT_GLEICHZ
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ハイビーム時のフォグ
      - nicht_aktiv : ハイビーム点灯時もフォグON :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ハイビーム時のフォグ
      - nicht_aktiv : ハイビーム点灯時もフォグON :heavy_check_mark:
- LH_UND_NSW_NICHT_GLEICHZ
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - パッシング時のフォグ
      - nicht_aktiv : パッシング時もフォグON :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - パッシング時のフォグ
      - nicht_aktiv : パッシング時もフォグON :heavy_check_mark:
- SL_FKT_MIT_NSW
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - フォグライトスモール連動
      - aktiv : 有効
      - nicht_aktiv :heavy_check_mark:

- WL_FL
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（ハイビーム）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_AL
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（ロービーム）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_NSL
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（リアフォグ）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_BLK_H
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（リアウィンカー）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_BLK_V
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（フロントウィンカー）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_POL
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（Corner Light）
      - soft_einschalten : 有効 :heavy_check_mark:
- WL_KZL
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（ナンバー灯）
      - soft_einschalten : 有効 :heavy_check_mark:
- 
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_NSW
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（フロントフォグ）
      - soft_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:
- WL_SL_2
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ウェルカムライト（ポジション2？）
      - soft_einschalten : 有効
      - hart_einschalten : 有効
      - nicht_aktiv :heavy_check_mark:


#### FRM（バルブチェック）

- KALTUE_AL_M1_6_M2_38
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ロービーム（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ロービーム（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_AL_M1_6_M2_38
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ロービーム（ウォーム）
      - aktiv : 有効 :heavy_check_mark:
      - nicht_aktiv : 無効
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ロービーム（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

- KALTUE_FL_M2_6_M1_04
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ハイビーム（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ハイビーム（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_FL_M2_6_M1_4
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ハイビーム（ウォーム）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ハイビーム（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_BFD_M1_5_M1_37
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- KALTUE_BL_M2_43_M2_9
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- KALTUE_BLM_M1_40
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- KALTUE_SML_M2_8_M2_32
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- KALTUE_RFS_L_M2_47
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- KALTUE_RFS_R_M1_9
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_BFD_M1_5_M1_37
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_BL_M2_43_M2_9
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_BLM_M1_40
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_SML_M2_8_M2_32
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_RFS_L_M2_47
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_RFS_R_M1_9
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ブレーキ灯＆ウィンカー（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_KZL_M2_49
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ナンバー灯（コールド）
      - aktiv : 有効 :heavy_check_mark:
      - nicht_aktiv : 無効
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ナンバー灯（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_KZL_M2_49
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ナンバー灯（ウォーム）
      - aktiv : 有効 :heavy_check_mark:
      - nicht_aktiv : 無効
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ナンバー灯（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

- KALTUE_RFS_R_M1_9
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - 後退灯（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_RFS_R_M1_9
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - 後退灯（ウォーム）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_NSW_M2_37_M1_3_C33
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - フォグランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_NSW_M2_37_M1_3_C33
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - フォグランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

- KALTUE_NSL_L_M2_51
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - リアフォグ（コールド）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - リアフォグ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
- KALTUE_NSL_R_M1_10
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - リアフォグ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_NSL_L_M2_51
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - リアフォグ（ウォーム）
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - リアフォグ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_NSL_R_M1_10
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - リアフォグ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効

- KALTUE_FRA_H_M2_45_M1_12
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- KALTUE_FRA_V_M1_13_M2_40
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- KALTUE_FRA_Z_M1_11_M2_44
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_FRA_H_M2_45_M1_12
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_FRA_V_M1_13_M2_40
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_FRA_Z_M1_11_M2_44
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - カーテシランプ（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_TFL_M1_1_M1_33
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - DRL（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_TFL_M2_1_M2_33
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - DRL（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_SL_1_M1_14_M2_41
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - Corner Lights？（コールド）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- KALTUE_SL_2_M1_16_M1_18
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - Corner Lights？（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_SL_1_M1_14_M2_41
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - Corner Lights？（ウォーム）
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- WARMUE_SL_2_M1_16_M1_18
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - Corner Lights？（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

- KALTUE_IB_M1_35
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - 不明（コールド）
      - nicht_aktiv : 無効 :heavy_check_mark:
- WARMUE_IB_M1_35
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - 不明（ウォーム）
      - nicht_aktiv : 無効 :heavy_check_mark:

### IHKA

- KLIMA_MIT_AUTO
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - 空調AUTO時エアコン動作
      - aktiv :heavy_check_mark:

### KOMBI

- DIG_SPEED_PERMANENT
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - デジタル速度表示
      - aktiv : 常に表示？ :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - デジタル速度表示
      - aktiv : 常に表示 :heavy_check_mark:
- BC_DIGITAL_V_KORREKTUR
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - 速度表示
      - aktiv :  2-7 MPH 増し :heavy_check_mark:
      - nicht_aktiv : 正確
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - 速度表示増し
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- CC_ZUENDSCHLUESSEL
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - ドアオープン警告
      - aktiv : 有効
      - nicht_aktiv : 無効 :heavy_check_mark:
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ドアオープン警告
      - nicht_aktiv : 無効 :heavy_check_mark:
- CC_TEMPERATURWARNUNG
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - 凍結警告
      - nicht_aktiv : 無効 :heavy_check_mark:

### SPEG

- MSA_TASTER_MEM_FUNKT
  - [car-auto-repair](https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/)
    - アイドリングストップ状態記憶
      - aktiv : 記憶する
      - nicht_aktiv :heavy_check_mark:
- FH_TIPP_AUF_BFTH
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ワンタッチウィンドウクローズ(運転席/助手席)
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- FH_TIPP_AUF_FATH
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - ワンタッチウィンドウクローズ(運転席/助手席)
      - aktiv :heavy_check_mark:
      - nicht_aktiv : 無効
- DWA_VERBAUT
  - [northamericanmotoring](https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html)
    - アラームシステム
      - aktiv : 有効 :heavy_check_mark:
