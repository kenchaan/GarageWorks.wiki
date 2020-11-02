- [Guide to R60 Coding I.pdf](https://github.com/kenchaan/GarageWorks/files/5323162/Guide.to.R60.Coding.I.pdf)
- [Guide to R60 Coding II.pdf](https://github.com/kenchaan/GarageWorks/files/5323163/Guide.to.R60.Coding.II.pdf)
- [各ランプ名](https://github.com/kenchaan/GarageWorks/files/5323161/names.txt)

# backup
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321216/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321217/NETTODAT.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321218/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321219/NETTODAT.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321220/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321221/NETTODAT.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321223/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321224/NETTODAT.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321225/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321226/NETTODAT.TRC.txt)
- RLS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5340390/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5340391/NETTODAT.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321227/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321228/NETTODAT.TRC.txt)

# results

[[Not found in my R60]]

- **NCSD** : NCS Dummy
- me : 出典不明/独自調査/前車実績
- car : https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- nam : https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

:heavy_check_mark: : 現車実績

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

### :heavy_check_mark: FH_ABSCHALTKRITERIUM : aktiv :arrow_right: nicht_aktiv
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

## FRM（バルブチェック系）

### KALTUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ1（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### WARMUE_SL_1_M1_14_M2_41 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ1（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（ホット） | nicht_aktiv : 無効

### KALTUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ2（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（コールド） | nicht_aktiv : 無効

### WARMUE_SL_2_M1_16_M1_18 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ2（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ポジションランプ（ホット） | nicht_aktiv : 無効

### KALTUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ロービーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | ロービーム（コールド） | nicht_aktiv : 無効
nam | ロービーム（コールド） | nicht_aktiv : 無効

### WARMUE_AL_M1_6_M2_38 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ロービーム（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
car | ロービーム（ホット） | nicht_aktiv : 無効
nam | ロービーム（ホット） | nicht_aktiv : 無効

### KALTUE_FL_M2_6_M1_04 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | ハイビーム（コールド） | nicht_aktiv : 無効
nam | ハイビーム（コールド） | nicht_aktiv : 無効

### WARMUE_FL_M2_6_M1_4 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ハイビーム（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
car | ハイビーム（ホット） | nicht_aktiv : 無効
nam | ハイビーム（ホット） | nicht_aktiv : 無効

### KALTUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ブレーキ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ブレーキ（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BL_M2_43_M2_9 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ブレーキ（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ブレーキ（ホット） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

### KALTUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | BrakeForceDisplay（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BFD_M1_5_M1_37 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | BrakeForceDisplay（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

### KALTUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フロントウィンカー（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_V_M1_13_M2_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フロントウィンカー（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（ホット） | nicht_aktiv : 無効
nam | カーテシランプ（ホット） | nicht_aktiv : 無効

### KALTUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアウィンカー（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_H_M2_45_M1_12 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアウィンカー（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | サイドウィンカー＆フロントウィンカー（ホット） | nicht_aktiv : 無効
nam | カーテシランプ（ホット） | nicht_aktiv : 無効

### KALTUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | サイドウィンカー（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リアウィンカー？（コールド） | nicht_aktiv : 無効
nam | カーテシランプ（コールド） | nicht_aktiv : 無効

### WARMUE_FRA_Z_M1_11_M2_44 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | サイドウィンカー（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リアウィンカー？（ホット） | nicht_aktiv : 無効
nam | カーテシランプ（ホット） | nicht_aktiv : 無効

### KALTUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フォグランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | フォグランプ（コールド） | nicht_aktiv : 無効

### WARMUE_NSW_M2_37_M1_3_C33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | フォグランプ（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | フォグランプ（ホット） | nicht_aktiv : 無効

### KALTUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ左（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
car | リアフォグ左（コールド） | nicht_aktiv : 無効
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_L_M2_51 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ左（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
car | リアフォグ左（ホット） | nicht_aktiv : 無効
nam | リアフォグ（ホット） | nicht_aktiv : 無効

### KALTUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ右（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | リアフォグ（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_R_M1_10 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアフォグ右（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | リアフォグ（ホット） | nicht_aktiv : 無効

### KALTUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ左（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（コールド） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_L_M2_47 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | バックランプ左（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（ホット） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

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
**NCSD** | バックランプ右（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | 不明（ホット） | nicht_aktiv : 無効
car |バックランプ右 （ホット） | nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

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
**NCSD** | ナンバー灯（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ナンバー灯（ホット） | nicht_aktiv : 無効
car | ナンバー灯（ホット） | nicht_aktiv : 無効
nam | ナンバー灯（ホット） | nicht_aktiv : 無効

### KALTUE_TFL_M1_1_M1_33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | デイライト（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | デイライト（コールド） | nicht_aktiv : 無効

### WARMUE_TFL_M2_1_M2_33 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | デイライト（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | デイライト（ホット） | nicht_aktiv : 無効

### KALTUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | コーナーランプ（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ポジション（コールド） | nicht_aktiv : 無効
nam | コーナーランプ（コールド） | nicht_aktiv : 無効

### WARMUE_POL_M2_50_M1_8 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | コーナーランプ（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ポジション（ホット） | nicht_aktiv : 無効
nam | コーナーランプ（ホット） | nicht_aktiv : 無効

### KALTUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | SideMarkerLight（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_SML_M2_8_M2_32 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | SideMarkerLight（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

### KALTUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | InteriorLight（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | 不明（コールド） | nicht_aktiv : 無効

### WARMUE_IB_M1_35 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | InteriorLight（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | 不明（ホット） | nicht_aktiv : 無効

### KALTUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | 不明（コールド） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（コールド） | nicht_aktiv : 無効

### WARMUE_BLM_M1_40 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | 不明（ホット） | aktiv : 有効<br>nicht_aktiv : 無効
nam | ブレーキ＆ウィンカー（ホット） | nicht_aktiv : 無効

## FRM（ウェルカムライト系）

### WL_DAUER : 14
source | description | values
-- | -- | --
**NCSD** | ウェルカムライト時間 | 秒

### WL_SL_1 : soft_einschalten
source | description | values
-- | -- | --
**NCSD** | ポジションランプ1 | soft_einschalten : 有効<br>nicht_aktiv : 無効

### WL_SL_2 : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプ2 | soft_einschalten : 有効<br>nicht_aktiv : 無効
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

### WL_BL : soft_einschalten
source | description | values
-- | -- | --
**NCSD** | ブレーキランプ | soft_einschalten : 有効<br>nicht_aktiv : 無効

### WL_BFD : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | BrakeForceDisplay | soft_einschalten : 有効<br>hart_einschalten : 有効<br>nicht_aktiv : 無効

### :heavy_check_mark: WL_FRA_V : nicht_aktiv :arrow_right: soft_einschalten
source | description | values
-- | -- | --
**NCSD** | フロントウィンカー | soft_einschalten : 有効<br>nicht_aktiv : 無効

### WL_FRA_H : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | リアウィンカー | soft_einschalten : 有効<br>nicht_aktiv : 無効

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

## FRM（デイライト）

### :heavy_check_mark: VERHALTEN_DRL_TFL_3R : drl_s :arrow_right: drl_tfl_off
source | description | values
-- | -- | --
**NCSD** | デイライト | drl_tfl_off : 無効<br>drls_ : USA（dedicated light）<br>drl_h : USA（ハイビーム）<br>drl_l : USA（ロービーム）<br>tfl_s : EU（dedicated light）

## FRM（その他）

### :heavy_check_mark: MIND_ANZ_ZYKL_TIPP_BLK[|_1|_2|_3] : 03 :arrow_right: 05
source | description | values
-- | -- | --
**NCSD** | ワンタッチターンシグナル | 回数
**me** | ワンタッチターンシグナル回数変更 | 03 : 3回<br>05 : 5回

### :heavy_check_mark: SIDEMARKER_US_MIT_FRA_V : nicht_aktiv :arrow_right: aktiv
source | description | values
-- | -- | --
**NCSD** | サイドマーカー（フロントウィンカー） | aktiv : 有効<br>nicht_aktiv : 無効
**me** | ウィンカーポジション | aktiv : 有効

### :heavy_check_mark: PWM_FRA_V_FKT_SIDEMARKER : 1000 :arrow_right: 0AAA
source | description | values
-- | -- | --
**NCSD** | サイドマーカー（フロントウィンカー）PWM | 電圧
**me** | ウィンカーポジション照度 | 1000 : 0%<br>0AAA : 12V

### ASP_KOMFORT_EINKLAPP : aktiv
source | description | values
-- | -- | --
**NCSD** | ミラー格納 | aktiv : 有効<br>nicht_aktiv : 無効
**me** | リモコンキーでドアミラー格納 | aktiv : 有効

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

### :heavy_check_mark: SL_FKT_MIT_NSW : nicht_aktiv :arrow_right: aktiv
source | description | values
-- | -- | --
**NCSD** | ポジションランプでのフォグ | aktiv : 有効<br>nicht_aktiv : 無効
**me** | フォグライトスモール連動 | aktiv : 有効
car | フォグライトスモール連動 | aktiv : 有効
nam | フォグライトスモール連動 | aktiv : 有効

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

### :heavy_check_mark: BC_V_KORREKTUR : aktiv :arrow_right: nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | 速度表示補正 | aktiv : 有効<br>nicht_aktiv : 無効

### :heavy_check_mark: BC_DIGITAL_V_KORREKTUR : aktiv :arrow_right: nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | デジタル速度表示補正 | aktiv : 有効<br>nicht_aktiv : 無効
car | 速度表示 | aktiv : 2-7 MPH 増し<br>nicht_aktiv : 正確
nam | 速度表示増し | nicht_aktiv : 無効

- aktiv
  - 32km/h @ 2速・2000rpm
  - 45km/h @ 3速・2000rpm
  - 59km/h @ 4速・2000rpm
  - 70km/h @ 5速・2000rpm
- nicht_aktiv
  - 30km/h @ 2速・2000rpm
  - 43km/h @ 3速・2000rpm
  - 56km/h @ 4速・2000rpm
  - 67km/h @ 5速・2000rpm

### CC_ZUENDSCHLUESSEL : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | ドアオープン時キー警告 | aktiv : 有効<br>nicht_aktiv : 無効
car | ドアオープン警告 | aktiv : 有効<br>nicht_aktiv : 無効
nam | ドアオープン警告 | nicht_aktiv : 無効

### :heavy_check_mark: CC_TEMPERATURWARNUNG : nicht_aktiv :arrow_right: aktiv
source | description | values
-- | -- | --
**NCSD** | 温度警告 | aktiv : 有効<br>nicht_aktiv : 無効
car | 凍結警告 | nicht_aktiv : 無効

## RLS

### FLC_SCHWELLWERT : wert_01
source | description | values
-- | -- | --
me | オートライト感度 | 

### :heavy_check_mark: FLC_SCHWELLWERT_SATZ : wert_01 :arrow_right: wert_02
source | description | values
-- | -- | --
**NCSD** | オートライト感度 | wert_01 : 高感度<br>wert_02 : 通常<br>wert_03 : 超高感度<br>wert_04 : 高感度

## SPEG

### MSA_TASTER_MEM_FUNKT : nicht_aktiv
source | description | values
-- | -- | --
**NCSD** | アイドリングストップ状態記憶 | aktiv : 有効<br>nicht_aktiv : 無効
car | アイドリングストップ状態 | aktiv : 記憶する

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