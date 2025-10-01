- [Guide to R60 Coding I.pdf](https://github.com/kenchaan/GarageWorks/files/5323162/Guide.to.R60.Coding.I.pdf)
- [Guide to R60 Coding II.pdf](https://github.com/kenchaan/GarageWorks/files/5323163/Guide.to.R60.Coding.II.pdf)
- [CodingPackAndDatenForR60](https://github.com/kenchaan/GarageWorks/releases/tag/_CodingPackAndDatenForR60)
- [各ランプ名](https://github.com/kenchaan/GarageWorks/files/5323161/names.txt)

# backup
## 2013S
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321216/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321217/NETTODAT.TRC.txt)
- CAS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321218/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321219/NETTODAT.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321220/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321221/NETTODAT.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321223/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321224/NETTODAT.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321225/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321226/NETTODAT.TRC.txt)
- RLS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5340390/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5340391/NETTODAT.TRC.txt)
- SPEG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/5321227/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/5321228/NETTODAT.TRC.txt)

## 2015SD
- ABG : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/13791828/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791829/NETTODAT.TRC.txt)
- CAS :  / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791833/NETTODAT.TRC.txt)
- FRM : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/13791835/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791836/NETTODAT.TRC.txt)
- IHKA : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/13791842/FSW_PSW.TRC.txt) / 
[NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791843/NETTODAT.TRC.txt)
- KOMBI : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/13791849/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791850/NETTODAT.TRC.txt)
- RLS : [FSW_PSW.TRC](https://github.com/kenchaan/GarageWorks/files/13791853/FSW_PSW.TRC.txt) / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791854/NETTODAT.TRC.txt)
- SPEG :  / [NETTODAT.TRC](https://github.com/kenchaan/GarageWorks/files/13791860/NETTODAT.TRC.txt)

# results

[[Not found in my R60]]

- NCS Dummy
- https://www.car-auto-repair.com/how-tobmw-mini-r56-coding-guide/
- https://www.northamericanmotoring.com/forums/electrical/220183-countryman-specific-coding-r60-guide.html

## ABG

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
SBR_FAHRER | シートベルト警告（運転席） | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | aktiv -> nicht_aktiv | aktiv
SBR_BEIFAHRER | シートベルト警告（助手席） | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
CC_GURTWARNUNG | 起動時シートベルト警告通知 | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | aktiv | aktiv
 
## CAS

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
KOMFORTOEFFNUNG_FB | (アンロック長押しで)ウィンドウオープン機能 | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
KOMFORTSCHLIESSUNG_FB | ロック長押しでウィンドウクローズ機能 | aktiv: 有効<br>nicht_aktiv: 無効 | nicht_aktiv -> aktiv | aktiv | nicht_aktiv -> aktiv
KMFRT_SCHLIESSEN | ロック時リモコンキー長押し時間 | x100ミリ秒 |  | 0x00 -> 0x05 | 0x0F -> 0x00
KMFRT_OEFFNEN | アンロック時リモコンキー長押し時間 | x100ミリ秒 |  | 0x19 -> 0x05 | 0x19 -> 0x05
KMFRT_SCHL_VORNE | 自動ウィンドウクローズ遅延時間（フロント） | x100ミリ秒 |  | 0x05 -> 0x01 | 0x05 -> 0x01
KMFRT_OEFF_HINTEN | 自動ウィンドウオープン遅延時間（リア） | x100ミリ秒 |  | 0x05 -> 0x01 | 0x05 -> 0x01
ER_KEYOUT_AUTOVR | キー抜去でロック解除機能 | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
SEL_ZV_SENDER_[1\|2\|3\|4] | アンロック1回で運転席のみ、2回ですべて（キーごとに設定） | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
FH_ABSCHALTKRITERIUM | ドアオープン後のパワーウィンドウ動作 | aktiv: 無効<br>nicht_aktiv: ドアが閉じるまで有効 |  | aktiv -> nicht_aktiv | aktiv -> nicht_aktiv
SONDERTASTE_PANIKALARM | リモコンボタン3長押しでアラーム&ウィンドウクローズ | panikalarm: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
ANLASSERSPERRE_KPS | クラッチペダルを踏んでエンジンスタート | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv |
ANLASSSPERRE_BLS | ブレーキペダルを踏んでエンジンスタート | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv |

## FRM
### バルブチェック系

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
[KALTUE\|WARMUE]<br>_SL_1_M1_14_M2_41 | ポジションランプ1 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | aktiv
[KALTUE\|WARMUE]<br>_SL_2_M1_16_M1_18 | ポジションランプ2 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_AL_M1_6_M2_38 | ロービーム | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv | KALTUE: nicht_aktiv<br>WARMUE: aktiv
KALTUE_FL_M2_6_M1_04 | ハイビーム(コールド) | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv | nicht_aktiv
WARMUE_FL_M2_6_M1_4 | ハイビーム(ホット) | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_BL_M2_43_M2_9 | ブレーキ | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_BFD_M1_5_M1_37 | BrakeForceDisplay | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_FRA_V_M1_13_M2_40 | フロントウィンカー | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | aktiv -> nicht_aktiv
[KALTUE\|WARMUE]<br>_FRA_H_M2_45_M1_12 | リアウィンカー | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | aktiv
[KALTUE\|WARMUE]<br>_FRA_Z_M1_11_M2_44 | サイドウィンカー | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_NSW_M2_37_M1_3_C33 | フォグランプ | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv -> nicht_aktiv | KALTUE: aktiv<br>WARMUE: nicht_aktiv
[KALTUE\|WARMUE]<br>_NSL_L_M2_51 | リアフォグ左 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_NSL_R_M1_10 | リアフォグ右 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv | aktiv
[KALTUE\|WARMUE]<br>_RFS_L_M2_47 | バックランプ左 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | aktiv
[KALTUE\|WARMUE]<br>_RFS_R_M1_9 | バックランプ右 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_KZL_M2_49 | ナンバー灯 | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | aktiv
KALTUE_TFL_M1_1_M1_33 | デイライト（コールド） | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WARMUE_TFL_M2_1_M2_33 | デイライト（ホット） | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_POL_M2_50_M1_8 | コーナーランプ | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_SML_M2_8_M2_32 | SideMarkerLight | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_IB_M1_35 | InteriorLight | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
[KALTUE\|WARMUE]<br>_BLM_M1_40 | 不明 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv

### ウェルカムライト系

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
WL_DAUER | ウェルカムライト時間 | x1秒 |  | 0x14 | 0x14
WL_SL_1 | ポジションランプ1 | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | soft_einschalten | soft_einschalten
WL_SL_2 | ポジションランプ2 | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_AL | ロービーム | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_FL | ハイビーム | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_BL | ブレーキランプ | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | soft_einschalten | nicht_aktiv
WL_BFD | BrakeForceDisplay | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_FRA_V | フロントウィンカー | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> soft_einschalten | nicht_aktiv -> soft_einschalten
WL_FRA_H | リアウィンカー | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_NSW | フロントフォグ | soft_einschalten: 有効<br>nicht_aktiv: 無効 | nicht_aktiv -> soft_einschalten | nicht_aktiv -> soft_einschalten | soft_einschalten
WL_NSL | リアフォグ | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
WL_KZL | ナンバー灯 | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | soft_einschalten | soft_einschalten
WL_POL | コーナーランプ | soft_einschalten: 有効<br>nicht_aktiv: 無効 |  | soft_einschalten | hart_einschalten

### デイライト

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
VERHALTEN_DRL_TFL_3R | デイライト | drl_tfl_off: 無効<br>drl_s: USA（dedicated light）<br>drl_h: USA（ハイビーム）<br>drl_l: USA（ロービーム）<br>tfl_s: EU（dedicated light） |  | drl_s -> drl_tfl_off -> drl_s | drl_tfl_off -> drl_s
DRL_TFL_MIT_KZL | デイライトのナンバー灯 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_SL_1 | デイライトのフェンダーマーカー | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_SL_2 | デイライトのテールライト下部 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_BL | デイライトのテールライト上部 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_SML_3R | デイライトのシティライト | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | nicht_aktiv -> aktiv
DRL_TFL_MIT_BLK_V_GED | デイライトのウィンカー（フロント） | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_NSW | デイライトのフロントフォグ | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
DRL_TFL_MIT_BFD | デイライトのBrakeForceDisplay | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv

### その他

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
MIND_ANZ_ZYKL_TIPP_BLK[\|_1\|_2\|_3] | ワンタッチターンシグナル | x1回 | 0x03 -> 0x05 | 0x03 -> 0x05 | 0x03 -> 0x05
SIDEMARKER_US_MIT_FRA_V | ウィンカーポジション（フロントウィンカー） | aktiv: 有効<br>nicht_aktiv: 無効 | nicht_aktiv -> aktiv | nicht_aktiv -> aktiv | nicht_aktiv → aktiv
PWM_FRA_V_FKT_SIDEMARKER | ウィンカーポジション（フロントウィンカー）照度 | 1000: 0%<br>06AA: 7.499V<br>0AAA: 12V | 0x1000 -> 0x0AAA | 0x1000 -> 0x0AAA -> 0x06AA | 0x1000 → 0x06AA
ASP_KOMFORT_EINKLAPP | リモコンキーでドアミラー格納 | aktiv: 有効<br>nicht_aktiv: 無効 | nicht_aktiv -> aktiv | aktiv | nicht_aktiv -> aktiv
FH_TUERAUF_STOP_MAUT_3R | ドアオープン時のワンタッチウィンドウ停止 | aktiv: 有効<br>nicht_aktiv: 無効 | aktiv -> nicht_aktiv | nicht_aktiv | aktiv -> nicht_aktiv
DOPPELBLINKIMPULS_WARNBLK | ダブルブリンクハザード | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
FL_UND_NSW_NICHT_GLEICHZ | ハイビーム時のフォグ消灯 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
LH_UND_NSW_NICHT_GLEICHZ | パッシング時のフォグ消灯 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
SL_FKT_MIT_NSW | ポジションランプでのフォグ連動 | aktiv: 有効<br>nicht_aktiv: 無効 | nicht_aktiv -> aktiv | nicht_aktiv -> aktiv -> nicht_aktiv | aktiv
FH_MAUT_ZU_FAT_ENABLE | 運転席ワンタッチウィンドウクローズ | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
FH_MAUT_ZU_BFT_ENABLE | 助手席ワンタッチウィンドウクローズ  | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
LED_BLINKER_VORNE | ⚠️ LEDウィンカー（フロント） |  |  | nicht_aktiv | nicht_aktiv
LED_BLINKER_HINTEN | ⚠️ LEDウィンカー（リア） |  |  | nicht_aktiv | nicht_aktiv

## IHKA

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
KLIMA_MIT_AUTO | 空調AUTO時エアコン動作有無 |  |  | aktiv | aktiv
AUTO_MAN_REC_RESET | ⚠️ エアコン設定記憶？外気導入記憶？ | aktiv: 初期化<br>nicht_aktiv: 記憶 |  | aktiv | aktiv

## KOMBI

item | description |values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
SCHALT_PKT_DAUERHAFT | 常にギアシフト表示 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | aktiv
DIG_SPEED_PERMANENT | 常にデジタル速度表示 | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
BC_V_KORREKTUR | 速度表示補正※ | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv -> nicht_aktiv | aktiv
BC_DIGITAL_V_KORREKTUR | デジタル速度表示補正※ | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv -> nicht_aktiv | aktiv
CC_ZUENDSCHLUESSEL | ドアオープン時キー警告 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
CC_TEMPERATURWARNUNG | 温度警告 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv -> aktiv | nicht_aktiv -> aktiv
TAG_LICHT_AN | デイライトON | aktiv: 有効<br>nicht_aktiv: 無効<br>TAG_LICHT_AUSと同時aktivでBCに表示 |  | aktiv | nicht_aktiv -> aktiv
TAG_LICHT_AUS | デイライトOFF | aktiv: 有効<br>nicht_aktiv: 無効<br>TAG_LICHT_ANと同時aktivでBCに表示 |  | aktiv | nicht_aktiv -> aktiv

### ※ 速度表示補正の動作

@2000rpm | aktiv | nicht_aktiv
-- | -- | --
2速 | 32km/h | 30km/h
3速 | 45km/h | 43km/h
4速 | 59km/h | 56km/h
5速 | 70km/h | 67km/h

## RLS

item | description | values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
KONFIG_RLS_REGEN | 雨が降ったらオートライト点灯 | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv -> nicht_aktiv | aktiv
KONFIG_RLS_GESCHW | 高速でオートライト点灯 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
FLC_SCHWELLWERT | オートライト感度 |  |  | wert_01 | wert_01
FLC_SCHWELLWERT_SATZ | オートライト感度 | wert_01: Sensitive<br>wert_02: Normal<br>wert_03: Slower<br>(wert_04)  |  | wert_01 -> ⚠️ wert_02 | wert_01
DEF_FLC_SCHWELLWERT_SATZ | オートライト感度 | 同上 |  | wert_02 -> wert_03 -> wert_02 | wert_02

## SPEG

item | description | values | 2014JCW | 2013S | 2015SD
-- | -- | -- | -- | -- | --
MSA_TASTER_MEM_FUNKT | アイドリングストップ状態記憶 | aktiv: 有効<br>nicht_aktiv: 無効 |  | nicht_aktiv | nicht_aktiv
FH_TIPP_AUF_FATH | ワンタッチウィンドウオープン（運転席） | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
FH_TIPP_AUF_BFTH | ワンタッチウィンドウオープン（助手席） | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv
DWA_VERBAUT | アラームシステム装備 | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | nicht_aktiv
SCHEINWERFERREINIGUNG | ヘッドライトクリーニング | aktiv: 有効<br>nicht_aktiv: 無効 |  | aktiv | aktiv