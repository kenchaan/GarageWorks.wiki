- [names.txt](https://github.com/kenchaan/GarageWorks/files/5305918/names.txt)
- [コーディングメモ.txt](https://github.com/kenchaan/GarageWorks/files/5305916/default.txt)

# backup
- ABG : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305829/FSW_PSW.TRC.txt)
- CAS : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305834/FSW_PSW.TRC.txt)
- FRM : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305841/FSW_PSW.TRC.txt)
- IHKA : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305842/FSW_PSW.TRC.txt)
- KOMBI : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305845/FSW_PSW.TRC.txt)
- SPEG : [FSW_PSW.TRC.txt](https://github.com/kenchaan/GarageWorks/files/5305847/FSW_PSW.TRC.txt)

# results

- me : 実績
- car : https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- nam : https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

## ABG

### :heavy_check_mark: SBR_FAHRER : aktiv
source | description | values
-- | -- | --
**me** | シートベルトアラーム | nicht_aktiv : 解除
car | シートベルト警告（運転席） |  
nam | シートベルト警告（運転席） | nicht_aktiv : 無効

### :heavy_check_mark: SBR_BEIFAHRER : aktiv
source | description | values
-- | -- | --
car | シートベルト警告（助手席） |  
nam | シートベルト警告（助手席） | nicht_aktiv : 無効

### :heavy_check_mark: CC_GURTWARNUNG : aktiv
source | description | values
-- | -- | --
**me** | シートベルト警告表示 | nicht_aktiv : 解除
car | 起動時シートベルト警告 |  

## CAS

### :heavy_check_mark: KOMFORTSCHLIESSUNG_FB : aktiv
source | description | values
-- | -- | --
**me** | ロック長押しでウィンドウクローズ機能 | aktiv : 有効
car | ロック長押しでウィンドウクローズ機能 | aktiv : 有効<br>nicht_aktiv : 無効
nam | ロック長押しでウィンドウクローズ機能 | aktiv : 有効

### :heavy_check_mark: ER_KEYOUT_AUTOVR : aktiv
source | description | values
-- | -- | --
car | キー抜去でロック解除機能 | aktiv : 有効
nam | キー抜去でロック解除機能 | aktiv : 有効

### :heavy_check_mark: SEL_ZV_SENDER_x : nicht_aktiv
source | description | values
-- | -- | --
car | アンロックで解除するドア（キーごとに設定） | aktiv : 運転席のみ<br>nicht_aktiv : すべて

### :heavy_check_mark: FH_ABSCHALTKRITERIUM : aktiv
source | description | values
-- | -- | --
car | IGNオフ後1分間ウィンドウ操作有効 | 
nam | ドア開けても1分間ウィンドウ停止しない | nicht_aktiv : 有効

### :heavy_check_mark: SONDERTASTE_PANIKALARM : nicht_aktiv
source | description | values
-- | -- | --
nam | リモコントランクボタン長押し | panikalarm : アラーム

## CHAMP

### RADIO_WEATHERBAND
source | description | values
-- | -- | --
car | 天気ラジオ | aktiv : 有効<br>nicht_aktiv : 無効
nam | 天気ラジオ | aktiv : 有効

### LEGAL_DISCLAIMER
source | description | values
-- | -- | --
car | リーガルディスクレーマー | ld_mit_timeout : 有効<br>kein_ld : 無効

### LEGAL_DISCLAIMER_TIME
source | description | values
-- | -- | --
**me** | リーガルディスクレーマー | kein_ld : 解除
nam | リーガルディスクレーマー | kein_ld : 無効

## FRM（バルブチェック系）

### :heavy_check_mark: KALTUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
nam | ポジションランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
nam | ポジションランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
car | ロービーム（コールド） | nicht_aktiv : 無効
nam | ロービーム（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
car | ロービーム（ウォーム） | nicht_aktiv : 無効
nam | ロービーム（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_FL_M2_6_M1_04 : nicht_aktiv
source | description | values
-- | -- | --
car | ハイビーム（コールド） | nicht_aktiv : 無効
nam | ハイビーム（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_FL_M2_6_M1_4 : nicht_aktiv
source | description | values
-- | -- | --
car | ハイビーム（ウォーム） | nicht_aktiv : 無効
nam | ハイビーム（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
**me** | ブレーキ（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
nam | ウィンカー（ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**me** | 不明（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**me** | 不明（ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
**me** | 不明（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
**me** | 不明（ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
nam | フォグランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
nam | フォグランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
car | リアフォグ左（コールド） | nicht_aktiv : 無効
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
car | リアフォグ左（ウォーム） | nicht_aktiv : 無効
nam | リアフォグ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
nam | リアフォグ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
car | バックランプ右（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
car |バックランプ右 （ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_KZL_M2_49 : nicht_aktiv
source | description | values
-- | -- | --
**me** | ナンバー灯（コールド） | nicht_aktiv : 無効
car | ナンバー灯（コールド） | nicht_aktiv : 無効
nam | ナンバー灯（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_KZL_M2_49 : nicht_aktiv
source | description | values
-- | -- | --
**me** | ナンバー灯（ウォーム） | nicht_aktiv : 無効
car | ナンバー灯（ウォーム） | nicht_aktiv : 無効
nam | ナンバー灯（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_TFL_M1_1_M1_33 : nicht_aktiv
source | description | values
-- | -- | --
nam | DRL | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_TFL_M2_1_M2_33 : nicht_aktiv
source | description | values
-- | -- | --
nam | DRL | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**me** | サイドウィンカー＆フロントウィンカー（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**me** | サイドウィンカー＆フロントウィンカー（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**me** | リアウィンカー？（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**me** | リアウィンカー？（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**me** | ポジション（コールド） | nicht_aktiv : 無効
nam | コーナーランプ（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**me** | ポジション（ウォーム） | nicht_aktiv : 無効
nam | コーナーランプ（ウォーム） | nicht_aktiv : 無効

### :heavy_check_mark: KALTUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
nam | 不明（コールド） | nicht_aktiv : 無効

### :heavy_check_mark: WARMUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
nam | 不明（ウォーム） | nicht_aktiv : 無効

## FRM（ウェルカムライト系）

### :heavy_check_mark: WL_SL_2 : nicht_aktiv
source | description | values
-- | -- | --
nam | ウェルカムライト（ポジション2？） | soft_einschalten : 有効<br>hart_einschalten : 有効

### :heavy_check_mark: WL_AL : nicht_aktiv
source | description | values
-- | -- | --
nam | ウェルカムライト（ロービーム） | soft_einschalten : 有効

### :heavy_check_mark: WL_FL : nicht_aktiv
source | description | values
-- | -- | --
nam | ウェルカムライト（ハイビーム） | soft_einschalten : 有効

### WL_BLK_V
source | description | values
-- | -- | --
nam | ウェルカムライト（フロントウィンカー） | soft_einschalten : 有効

### WL_BLK_H
source | description | values
-- | -- | --
nam | ウェルカムライト（リアウィンカー） | soft_einschalten : 有効

### :heavy_check_mark: WL_NSW : nicht_aktiv :arrow_right: soft_einschalten 
source | description | values
-- | -- | --
**me** | ウェルカムライト（フロントフォグ） | soft_einschalten : 有効
nam | ウェルカムライト（フロントフォグ） | soft_einschalten : 有効

### :heavy_check_mark: WL_NSL : nicht_aktiv
source | description | values
-- | -- | --
nam | ウェルカムライト（リアフォグ） | soft_einschalten : 有効

### :heavy_check_mark: WL_KZL : soft_einschalten
source | description | values
-- | -- | --
nam | ウェルカムライト（ナンバー灯） | soft_einschalten : 有効

### :heavy_check_mark: WL_POL : soft_einschalten
source | description | values
-- | -- | --
nam | ウェルカムライト（コーナーランプ） | soft_einschalten : 有効

## FRM（DRL）

### :heavy_check_mark: VERHALTEN_DRL_TFL : 
source | description | values
-- | -- | --
car | DRLのなにか | drl_l : <br>drl_tfl_off : <br>drl_s : 

### :heavy_check_mark: VERHALTEN_DRL_TFL_3R : drl_s
source | description | values
-- | -- | --

### DRL_TFL_BLK_V_GED
source | description | values
-- | -- | --
car |  | nicht_aktiv : 

### DRL_TFL_KZL
source | description | values
-- | -- | --
car |  | nicht_aktiv : 

### DRL_TFL_RL_BL
source | description | values
-- | -- | --
car |  | nicht_aktiv : 

### DRL_TFL_RL_BL_1
source | description | values
-- | -- | --
car |  | nicht_aktiv : 

### DRL_TFL_RL_BL_2
source | description | values
-- | -- | --
car |  | nicht_aktiv : 

## FRM（その他）

### :heavy_check_mark: SIDEMARKER_US_MIT_FRA_V : nicht_aktiv
source | description | values
-- | -- | --
**me** | ウィンカーポジション | aktiv : 有効

### :heavy_check_mark: ASP_KOMFORT_EINKLAPP : aktiv
source | description | values
-- | -- | --
**me** | リモコンキーでドアミラー格納 | aktiv : 有効

### TUERAUF_STOP_MAUT
source | description | values
-- | -- | --
car | ドアオープン時のオードウィンドウ動作 | aktiv : 自動停止<br>nicht_aktiv : 停止しない

### TUERAUF_STOP_MAUT_3R
source | description | values
-- | -- | --
nam | ドアオープン時のオードウィンドウ動作 | nicht_aktiv : 停止しない

### :heavy_check_mark: FH_TUERAUF_STOP_MAUT_3R : nicht_aktiv
source | description | values
-- | -- | --
**me** | ドアオープンでもウィンドウクローズ | nicht_aktiv : 有効

### :heavy_check_mark: DOPPELBLINKIMPULS_WARNBLK : nicht_aktiv
source | description | values
-- | -- | --
car | ダブルブリンクハザード | 
nam | ダブルブリンクハザード | aktiv : 有効

### :heavy_check_mark: FL_UND_NSW_NICHT_GLEICHZ : nicht_aktiv
source | description | values
-- | -- | --
car | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON
nam | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON

### :heavy_check_mark: LH_UND_NSW_NICHT_GLEICHZ : nicht_aktiv
source | description | values
-- | -- | --
car | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON
nam | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON

### :heavy_check_mark: SL_FKT_MIT_NSW : nicht_aktiv
source | description | values
-- | -- | --
**me** | フォグライトスモール連動 | aktiv : 有効
car | フォグライトスモール連動 | aktiv : 有効
nam | フォグライトスモール連動 | aktiv : 有効

### FH_MAUT_ZU_ACTIV_FAT
source | description | values
-- | -- | --
car | 運転席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

### FH_MAUT_ZU_ACTIV_BFT
source | description | values
-- | -- | --
car | 助手席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

### :heavy_check_mark: FH_MAUT_ZU_FAT_ENABLE : aktiv
source | description | values
-- | -- | --
car | 運転席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

### :heavy_check_mark: FH_MAUT_ZU_BFT_ENABLE : aktiv
source | description | values
-- | -- | --
car | 助手席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

## IHKA

### :heavy_check_mark: KLIMA_MIT_AUTO : aktiv
source | description | values
-- | -- | --
car | 空調AUTO時エアコン動作有無 | 

## KOMBI

### :heavy_check_mark: SCHALT_PKT_DAUERHAFT : nicht_aktiv
source | description | values
-- | -- | --
car | 推奨シフト | aktiv : 有効

### :heavy_check_mark: DIG_SPEED_PERMANENT : aktiv
source | description | values
-- | -- | --
car | デジタル速度表示 | aktiv : 常に表示？
nam | デジタル速度表示 | aktiv : 常に表示

### :heavy_check_mark: BC_DIGITAL_V_KORREKTUR : aktiv
source | description | values
-- | -- | --
car | 速度表示 | aktiv : 2-7 MPH 増し<br>nicht_aktiv : 正確
nam | 速度表示増し | nicht_aktiv : 無効

### :heavy_check_mark: CC_ZUENDSCHLUESSEL : nicht_aktiv
source | description | values
-- | -- | --
car | ドアオープン警告 | aktiv : 有効<br>nicht_aktiv : 無効
nam | ドアオープン警告 | nicht_aktiv : 無効

### :heavy_check_mark: CC_TEMPERATURWARNUNG : nicht_aktiv
source | description | values
-- | -- | --
car | 凍結警告 | nicht_aktiv : 無効

## SPEG

### :heavy_check_mark: MSA_TASTER_MEM_FUNKT : nicht_aktiv
source | description | values
-- | -- | --
car | アイドリングストップ状態記憶 | aktiv : 記憶する

### :heavy_check_mark: FH_TIPP_AUF_BFTH : aktiv
source | description | values
-- | -- | --
nam | ワンタッチウィンドウクローズ(運転席/助手席) | nicht_aktiv : 無効

### :heavy_check_mark: FH_TIPP_AUF_FATH : aktiv
source | description | values
-- | -- | --
nam | ワンタッチウィンドウクローズ(運転席/助手席) | nicht_aktiv : 無効

### :heavy_check_mark: DWA_VERBAUT : aktiv
source | description | values
-- | -- | --
car | アラームシステム警告灯 | aktiv : 有効
nam | アラームシステム | aktiv : 有効