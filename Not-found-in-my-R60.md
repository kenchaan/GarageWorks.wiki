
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
**me** | ナビ操作禁止解除 | km/h<br>FF(255km/h)で実質解除

## FRM（バルブチェック系）

### KALTUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（コールド） | nicht_aktiv : 無効

### WARMUE_NSL_R_M2_51
source | description | values
-- | -- | --
car | リアフォグ右（ウォーム） | nicht_aktiv : 無効

### KALTUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（コールド） | nicht_aktiv : 無効

### WARMUE_RFS_L_M1_9
source | description | values
-- | -- | --
car | バックランプ左（ウォーム） | nicht_aktiv : 無効

## FRM（ウェルカムライト系）

### WL_BLK_V
source | description | values
-- | -- | --
nam | フロントウィンカー | soft_einschalten : 有効

### WL_BLK_H
source | description | values
-- | -- | --
nam | リアウィンカー | soft_einschalten : 有効

## FRM（デイライト）

### VERHALTEN_DRL_TFL
source | description | values
-- | -- | --
car | デイライトのなにか | drl_l : <br>drl_tfl_off : <br>drl_s : 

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

### TUERAUF_STOP_MAUT
source | description | values
-- | -- | --
car | ドアオープン時のオードウィンドウ動作 | aktiv : 自動停止<br>nicht_aktiv : 停止しない

### TUERAUF_STOP_MAUT_3R
source | description | values
-- | -- | --
nam | ドアオープン時のオードウィンドウ動作 | nicht_aktiv : 停止しない

### FH_MAUT_ZU_ACTIV_FAT
source | description | values
-- | -- | --
car | 運転席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効

### FH_MAUT_ZU_ACTIV_BFT
source | description | values
-- | -- | --
car | 助手席ワンタッチウィンドウ | aktiv : 有効<br>nicht_aktiv : 無効