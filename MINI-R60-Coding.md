- [names.txt](https://github.com/kenchaan/GarageWorks/files/5305918/names.txt)
- [コーディングメモ.txt](https://github.com/kenchaan/GarageWorks/files/5305916/default.txt)

# backup
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321216/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321217/NETTODAT.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321218/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321219/NETTODAT.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321220/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321221/NETTODAT.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321223/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321224/NETTODAT.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321225/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321226/NETTODAT.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321227/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321228/NETTODAT.TRC.txt)

# results

- **NCSD** : NCS Dummy
- me : 独自調査
- car : https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- nam : https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

[[Not found in my R60]]

## ABG

### SBR_FAHRER : aktiv
source | description | values
-- | -- | --
**NCSD** | シートベルト警告（運転席） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | シートベルトアラーム | nicht_aktiv : 解除
car | シートベルト警告（運転席） |  
nam | シートベルト警告（運転席） | nicht_aktiv : 無効

### SBR_BEIFAHRER : aktiv
source | description | values
-- | -- | --
**NCSD** | シートベルト警告（助手席） | aktiv : 有効<br>nicht_aktiv : 無効
car | シートベルト警告（助手席） |  
nam | シートベルト警告（助手席） | nicht_aktiv : 無効

### CC_GURTWARNUNG : aktiv
source | description | values
-- | -- | --
**NCSD** | シートベルト警告通知 | aktiv : 有効<br>nicht_aktiv : 無効
**me** | シートベルト警告表示 | nicht_aktiv : 解除
car | 起動時シートベルト警告 |  

## CAS

### KOMFORTSCHLIESSUNG_FB : aktiv
source | description | values
-- | -- | --
**NCSD** | ロック長押しでウィンドウクローズ機能 | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ロック長押しでウィンドウクローズ機能 | aktiv : 有効
car | ロック長押しでウィンドウクローズ機能 | aktiv : 有効<br>nicht_aktiv : 無効
nam | ロック長押しでウィンドウクローズ機能 | aktiv : 有効

### KMFRT_SCHLIESSEN : 00
source | description | values
-- | -- | --
**NCSD** | リモコンキー長押し時間 | 秒
**me** | リモコンキー長押し時間 | 

### KMFRT_SCHL_VORNE : 05
source | description | values
-- | -- | --
**NCSD** | 自動ウィンドウクローズ遅延時間 | 100ミリ秒
**me** | リモコンキーでウィンドウオープン フロント遅延 | 

### KMFRT_OEFF_HINTEN : 05
source | description | values
-- | -- | --
**NCSD** | 自動ウィンドウクローズ遅延時間 | 100ミリ秒
**me** | リモコンキーでウィンドウオープン リア遅延 | 

### ER_KEYOUT_AUTOVR : aktiv
source | description | values
-- | -- | --
**NCSD** | キー抜去でロック解除機能 | aktiv : 有効<br>nicht_aktiv : 無効
car | キー抜去でロック解除機能 | aktiv : 有効
nam | キー抜去でロック解除機能 | aktiv : 有効

### SEL_ZV_SENDER_[1|2|3|4] : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | アンロック1回で運転席のみ、2回ですべて（キーごとに設定） | aktiv : 有効<br>nicht_aktiv : 無効
car | アンロックで解除するドア（キーごとに設定） | aktiv : 運転席のみ<br>nicht_aktiv : すべて

### FH_ABSCHALTKRITERIUM : aktiv
source | description | values
-- | -- | --
**NCSD** | ドアオープン後のパワーウィンドウ動作 | aktiv : 無効<br>nicht_aktiv : ドアが閉じるまで有効
car | IGNオフ後1分間ウィンドウ操作有効 | 
nam | ドア開けても1分間ウィンドウ停止しない | nicht_aktiv : 有効

### SONDERTASTE_PANIKALARM : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リモコンボタン3長押しでアラーム&ウィンドウクローズ | panikalarm : 有効<br>nicht_aktiv : 無効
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

### SPEEDLOCK_X_KMH_[MIN|MAX]
source | description | values
-- | -- | --
**me** | ナビ操作禁止解除 | FFで実質解除だったはず……

## FRM（バルブチェック系）

### KALTUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### WARMUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### WARMUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ロービーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | ロービーム（コールド） | nicht_aktiv : 無効
nam | ロービーム（コールド） | nicht_aktiv : 無効

### WARMUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ロービーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
car | ロービーム（ウォーム） | nicht_aktiv : 無効
nam | ロービーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_FL_M2_6_M1_04 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | ハイビーム（コールド） | nicht_aktiv : 無効
nam | ハイビーム（コールド） | nicht_aktiv : 無効

### WARMUE_FL_M2_6_M1_4 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
car | ハイビーム（ウォーム） | nicht_aktiv : 無効
nam | ハイビーム（ウォーム） | nicht_aktiv : 無効

### KALTUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | brake force display（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | brake force display（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ブレーキ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ブレーキ（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ブレーキ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ブレーキ（ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | side maker light（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | side marker light（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ左（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ左（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ右（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（コールド） | nicht_aktiv : 無効
car | バックランプ右（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_R_M1_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ右（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（ウォーム） | nicht_aktiv : 無効
car |バックランプ右 （ウォーム） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フォグランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | フォグランプ（コールド） | nicht_aktiv : 無効

### WARMUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フォグランプ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | フォグランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ左（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | リアフォグ左（コールド） | nicht_aktiv : 無効
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ左（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
car | リアフォグ左（ウォーム） | nicht_aktiv : 無効
nam | リアフォグ（ウォーム） | nicht_aktiv : 無効

### KALTUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ右（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ右（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | リアフォグ（ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（ウォーム） | nicht_aktiv : 無効

### KALTUE_KZL_M2_49 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ナンバー灯（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ナンバー灯（コールド） | nicht_aktiv : 無効
car | ナンバー灯（コールド） | nicht_aktiv : 無効
nam | ナンバー灯（コールド） | nicht_aktiv : 無効

### WARMUE_KZL_M2_49 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ナンバー灯（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ナンバー灯（ウォーム） | nicht_aktiv : 無効
car | ナンバー灯（ウォーム） | nicht_aktiv : 無効
nam | ナンバー灯（ウォーム） | nicht_aktiv : 無効

### KALTUE_TFL_M1_1_M1_33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | DRL（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | DRL（コールド） | nicht_aktiv : 無効

### WARMUE_TFL_M2_1_M2_33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | DRL（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | DRL（ウォーム） | nicht_aktiv : 無効

### KALTUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー後（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー後（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー前（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー前（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー横（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リアウィンカー？（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ウィンカー横（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リアウィンカー？（ウォーム） | nicht_aktiv : 無効
nam | カーテシランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | コーナーランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ポジション（コールド） | nicht_aktiv : 無効
nam | コーナーランプ（コールド） | nicht_aktiv : 無効

### WARMUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | コーナーランプ（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ポジション（ウォーム） | nicht_aktiv : 無効
nam | コーナーランプ（ウォーム） | nicht_aktiv : 無効

### KALTUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | interior light（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | 不明（コールド） | nicht_aktiv : 無効

### WARMUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | interior light（ウォーム） | aktiv : 有効<br>nicht_aktiv : 無効
nam | 不明（ウォーム） | nicht_aktiv : 無効

## FRM（ウェルカムライト系）

### WL_SL_1 : soft_einschalten
source | description | values
-- | -- | --
**NCSD** | ポジションランプ | soft_einschalten : 有効<br>nicht_aktiv : 無効

### WL_SL_2 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ 2 | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | ポジション2？ | soft_einschalten : 有効<br>hart_einschalten : 有効

### WL_AL : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ロービーム | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | ロービーム | soft_einschalten : 有効

### WL_FL : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | ハイビーム | soft_einschalten : 有効

### WL_BLK_V
source | description | values
-- | -- | --
nam | フロントウィンカー | soft_einschalten : 有効

### WL_BLK_H
source | description | values
-- | -- | --
nam | リアウィンカー | soft_einschalten : 有効

### :heavy_check_mark: WL_NSW : nicht_aktiv :arrow_right: soft_einschalten
source | description | values
-- | -- | --
**NCSD** | フロントフォグ | soft_einschalten : 有効<br>nicht_aktiv : 無効
**me** | フロントフォグ | soft_einschalten : 有効
nam | フロントフォグ | soft_einschalten : 有効

### WL_NSL : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | リアフォグ | soft_einschalten : 有効

### WL_KZL : soft_einschalten
source | description | values
-- | -- | --
**NCSD** | ナンバー灯 | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | ナンバー灯 | soft_einschalten : 有効

### WL_POL : soft_einschalten
source | description | values
-- | -- | --
**NCSD** | corner light | soft_einschalten : 有効<br>nicht_aktiv : 無効
nam | コーナーランプ | soft_einschalten : 有効

## FRM（DRL）

### VERHALTEN_DRL_TFL
source | description | values
-- | -- | --
car | DRLのなにか | drl_l : <br>drl_tfl_off : <br>drl_s : 

### VERHALTEN_DRL_TFL_3R : drl_s
source | description | values
-- | -- | --
**NCSD** | DRL | drl_tfl_off : 無効<br>drls_ : USA（dedicated light）<br>drl_h : USA（ハイビーム）<br>drl_l : USA（ロービーム）<br>tfl_s : EU（dedicated light）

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

### :heavy_check_mark: MIND_ANZ_ZYKL_TIPP_BLK[|_1|_2|_3] : 03 :arrow_right: 05
source | description | values
-- | -- | --
**NCSD** | ワンタッチターンシグナル | 回数
**me** | ワンタッチターンシグナル回数変更 | 03 : 3回<br>05 : 5回

### :heavy_check_mark: SIDEMARKER_US_MIT_FRA_V : nicht_aktiv :arrow_right: aktiv
source | description | values
-- | -- | --
**NCSD** | サイドマーカー（ウィンカー前） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ウィンカーポジション | aktiv : 有効

### :heavy_check_mark: PWM_FRA_V_FKT_SIDEMARKER : 1000 :arrow_right: 0AAA
source | description | values
-- | -- | --
**NCSD** | サイドマーカー（ウィンカー前）PWM | 電圧
**me** | ウィンカーポジション照度 | 1000 : 0%<br>0AAA : 12V

### ASP_KOMFORT_EINKLAPP : aktiv
source | description | values
-- | -- | --
**NCSD** | ミラー格納 | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リモコンキーでドアミラー格納 | aktiv : 有効

### TUERAUF_STOP_MAUT
source | description | values
-- | -- | --
car | ドアオープン時のオードウィンドウ動作 | aktiv : 自動停止<br>nicht_aktiv : 停止しない

### TUERAUF_STOP_MAUT_3R
source | description | values
-- | -- | --
nam | ドアオープン時のオードウィンドウ動作 | nicht_aktiv : 停止しない

### FH_TUERAUF_STOP_MAUT_3R : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ドアオープン時のワンタッチウィンドウ停止 | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ドアオープンでもウィンドウクローズ | nicht_aktiv : 有効

### DOPPELBLINKIMPULS_WARNBLK : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ダブルブリンクハザード | : aktiv : 有効<br>nicht_aktiv : 無効
car | ダブルブリンクハザード | 
nam | ダブルブリンクハザード | aktiv : 有効

### FL_UND_NSW_NICHT_GLEICHZ : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム時のフォグ消灯 | aktiv : 有効<br>nicht_aktiv : 無効
car | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON
nam | ハイビーム時のフォグ | nicht_aktiv : ハイビーム点灯時もフォグON

### LH_UND_NSW_NICHT_GLEICHZ : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | パッシング時のフォグ消灯 | aktiv : 有効<br>nicht_aktiv : 無効
car | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON
nam | パッシング時のフォグ | nicht_aktiv : パッシング時もフォグON

### SL_FKT_MIT_NSW : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプでのフォグ | aktiv : 有効<br>nicht_aktiv : 無効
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

### FH_MAUT_ZU_FAT_ENABLE : aktiv
source | description | values
-- | -- | --
**NCSD** | 運転席ワンタッチウィンドウクローズ | aktiv : 有効<br>nicht_aktiv : 無効
car | 運転席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

### FH_MAUT_ZU_BFT_ENABLE : aktiv
source | description | values
-- | -- | --
**NCSD** | 助手席ワンタッチウィンドウクローズ | aktiv : 有効<br>nicht_aktiv : 無効
car | 助手席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

## IHKA

### KLIMA_MIT_AUTO : aktiv
source | description | values
-- | -- | --
car | 空調AUTO時エアコン動作有無 | 

## KOMBI

### SCHALT_PKT_DAUERHAFT : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | 常にギアシフト表示 | aktiv : 有効<br>nicht_aktiv : 無効
car | 推奨シフト | aktiv : 有効

### DIG_SPEED_PERMANENT : aktiv
source | description | values
-- | -- | --
**NCSD** | 常にデジタル速度表示 | aktiv : 有効<br>nicht_aktiv : 無効
car | デジタル速度表示 | aktiv : 常に表示？
nam | デジタル速度表示 | aktiv : 常に表示

### BC_V_KORREKTUR : aktiv
source | description | values
-- | -- | --
**NCSD** | 速度表示補正 | aktiv : 有効<br>nicht_aktiv : 無効

### BC_DIGITAL_V_KORREKTUR : aktiv
source | description | values
-- | -- | --
**NCSD** | デジタル速度表示補正 | aktiv : 有効<br>nicht_aktiv : 無効
car | 速度表示 | aktiv : 2-7 MPH 増し<br>nicht_aktiv : 正確
nam | 速度表示増し | nicht_aktiv : 無効

### CC_ZUENDSCHLUESSEL : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ドアオープン時キー警告 | aktiv : 有効<br>nicht_aktiv : 無効
car | ドアオープン警告 | aktiv : 有効<br>nicht_aktiv : 無効
nam | ドアオープン警告 | nicht_aktiv : 無効

### CC_TEMPERATURWARNUNG : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | 温度警告 | aktiv : 有効<br>nicht_aktiv : 無効
car | 凍結警告 | nicht_aktiv : 無効

## SPEG

### MSA_TASTER_MEM_FUNKT : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | アイドリングストップ状態記憶 | aktiv : 有効<br>nicht_aktiv : 無効
car | アイドリングストップ状態記憶 | aktiv : 記憶する

### FH_TIPP_AUF_BFTH : aktiv
source | description | values
-- | -- | --
**NCSD** | ワンタッチウィンドウオープン（助手席） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ワンタッチウィンドウクローズ（運転席/助手席） | nicht_aktiv : 無効

### FH_TIPP_AUF_FATH : aktiv
source | description | values
-- | -- | --
**NCSD** | ワンタッチウィンドウオープン（運転席） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ワンタッチウィンドウクローズ（運転席/助手席） | nicht_aktiv : 無効

### DWA_VERBAUT : aktiv
source | description | values
-- | -- | --
**NCSD** | アラームシステム装備 | aktiv : 有効<br>nicht_aktiv : 無効
car | アラームシステム警告灯 | aktiv : 有効
nam | アラームシステム | aktiv : 有効