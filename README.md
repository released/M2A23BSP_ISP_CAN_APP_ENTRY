# M2A23 CAN ISP APP Entry

本專案示範在 M2A23 APROM 應用程式執行期間，辨識 Nu-Link2-Pro CAN ISP bridge 的連線要求。

APP 在適當時間重置 MCU，使**原始 BSP `ISP_CAN`** 可重新取得後續 ISP Tool 命令。

**本範例使用原始 M2A23 BSP ISP CAN boot code + Nu-Link2-Pro（ISP bridge mode 2）+ ISP Tool。**

**APP entry 的功能修改集中在 APP code。**

- LDROM 沿用 BSP CAN ISP 通訊流程。
- Nu-Link2-Pro 使用原廠 bridge firmware。
- 不需為此功能修改 boot 的命令處理或 bridge firmware。

專案由兩部分組成：

- `SampleCode/Template/ISP_CAN`：**原始 M2A23 BSP CAN ISP**，燒錄至 LDROM。
- `SampleCode/Template/AP`：APP 主程式與 service，包含可獨立移植的 `app_can_isp_entry.c/.h`。

Boot linker 起始位址與 Config 依「初次燒錄」設定。

APP 沿用 `M2A23BSP_ISP_CAN_PWM_LIN` 的主程式與 service 架構。

本範例移除不需要的 GPIO、LIN、ADC、PWM 功能。

`ISP_CAN` 不需加入應用程式 checksum 檢查，也不需修改 ISP Tool 或**原始 BSP CAN ISP 通訊流程**。

## 運作流程

1. Nu-Link2-Pro 進入 ISP bridge mode 2，ISP Tool 選擇 CAN 並送出連線要求。
2. APROM 收到 Standard CAN ID `0x487`、DLC 8、資料 `00 00 00 B1 00 00 00 00`。
3. `APP_CAN_ISP_ENTRY_OnRx()` 完整比對 frame 後啟動非阻塞延遲。
4. `APP_CAN_ISP_ENTRY_Process()` 在預設 `4960 ms` 後呼叫 `SYS_ResetChip()`。
5. Config 設為 `Boot from LDROM w/ IAP`，因此 MCU reset 後由 LDROM 的 `ISP_CAN` 啟動。
6. ISP Tool 約每 5 秒重送連線要求；LDROM 接收下一次要求後進入 CAN ISP 更新流程。

- 預設延遲為 `4960 ms`，可由 `APP_CAN_ISP_ENTRY_RESET_DELAY_MS` 調整。
- 此時間用於讓 reset 發生在 ISP Tool 下一次週期性連線要求之前。
- 此值不是 CAN ISP protocol 的固定參數。

### APP 的主要修改位置

| 位置 | 整合內容 |
| --- | --- |
| `AP/app_can_isp_entry.c/.h` | 封裝 exact filter 設定、完整 frame 比對及延遲 reset。 |
| `AP/drv_can_fd.c` 的 `CAN_Init()` | 定義保留的 `CAN_APP_ISP_ENTRY_SID_FILTER_INDEX`，呼叫 `APP_CAN_ISP_ENTRY_Init()`。 |
| `AP/drv_can_fd.c` 的 `CAN_Process()` | FIFO0、FIFO1 成功讀取 frame 後，在既有 parser 前呼叫 `APP_CAN_ISP_ENTRY_OnRx()`。 |
| `AP/main.c` 的 `loop()` | 在 `CAN_Process(get_tick())` 後呼叫 `APP_CAN_ISP_ENTRY_Process(get_tick())`。 |

表中 `AP/` 為 `SampleCode/Template/AP/`。

目前 RX observer 在主迴圈的 `CAN_Process()` 執行，並非在 CAN ISR 內執行 reset。

```mermaid
flowchart TD
    accTitle: APP CAN ISP entry 整合流程
    accDescr: CAN_Init 安裝保留的 ISP filter，主迴圈先處理 RX observer 與既有 parser，再由 service 判斷延遲是否到期；只有待處理要求到期才 reset 至 LDROM。
    INIT["CAN_Init(): CANFD_Open 與既有設定"] --> FILTER["APP_CAN_ISP_ENTRY_Init()<br/>安裝保留的 0x487 filter"]
    FILTER --> OK{"filter 設定成功？"}
    OK -- 否 --> LOG["印出 filter init failed"]
    OK -- 是 --> ENABLE["既有 GFC、RX interrupt 與 Normal mode"]
    LOG --> ENABLE
    ENABLE --> LOOP["loop(): CAN_Process(get_tick())"]
    LOOP --> RX{"FIFO0 / FIFO1 有 frame？"}
    RX -- 是 --> OBS["APP_CAN_ISP_ENTRY_OnRx()<br/>逐項比對；符合才記錄 reset 要求"]
    OBS --> PARSE["既有 RX log 與 parser<br/>繼續處理剩餘 frame"]
    PARSE --> RX
    RX -- 否 --> SERVICE["APP_CAN_ISP_ENTRY_Process(get_tick())"]
    SERVICE --> DUE{"有 pending 要求<br/>且延遲已到期？"}
    DUE -- 否 --> WORK["繼續既有 APP 工作"]
    WORK --> LOOP
    DUE -- 是 --> RESET["停用 IRQ、解鎖 protected register<br/>SYS_ResetChip()"]
    RESET --> BOOT["Config: Boot from LDROM w/ IAP<br/>啟動原始 BSP ISP_CAN，等待後續 ISP 命令"]
```

### APP 的 Reset 條件

以下條件對應 [APP_CAN_ISP_ENTRY_OnRx()](SampleCode/Template/AP/app_can_isp_entry.c)。

**所有 frame 條件必須同時符合，才會建立延遲 reset 要求。**

判斷不只檢查 ID，也不只檢查資料中是否有 `B1`。

| 檢查欄位 | 必須符合的條件 | 不符合時的行為 |
| --- | --- | --- |
| `eIdType` | `eCANFD_SID`，Standard 11-bit ID | Extended ID 即使數值也是 `0x487`，仍不觸發此 reset 流程。 |
| `eFrmType` | `eCANFD_DATA_FRM`，Data frame | Remote frame 不觸發。 |
| `bFDFormat` | `0U`，Classical CAN | CAN FD frame 即使只有 8 bytes，仍不觸發。 |
| `u32Id` | `APP_CAN_ISP_ENTRY_REQUEST_ID`，目前為 `0x487UL` | 其他 CAN ID 不觸發。 |
| `u32DLC` | `8`，恰好 8 bytes | 長度不同不觸發。 |
| `au8Data[0..7]` | 完整等於 `00 00 00 B1 00 00 00 00` | `memcmp()` 比對全部 8 bytes，任一 byte 不同都不觸發。 |

- `psRxMsg == NULL` 時直接返回。
- 已有 `s_u8ResetPending` 時直接返回，不更新原先計時起點。
- Data 的 byte index 從 `0` 起算：`B1` 位於 `au8Data[3]`，其餘七個 bytes 都必須為 `00`。
- 所有條件符合後，只設定 `s_u32ResetRequestTick` 與 `s_u8ResetPending`，**不會在 `OnRx()` 立即 reset**。
- 主迴圈持續呼叫 `APP_CAN_ISP_ENTRY_Process()`，以 1 ms tick 判斷延遲是否到期。
- 延遲由 `APP_CAN_ISP_ENTRY_RESET_DELAY_MS` 決定，預設 `4960 ms`。
- 延遲到期後，才呼叫 `SYS_ResetChip()`。
- 等待期間再次收到相同要求，不會重新計時。
- 不符合的 frame 不會取消已成立的 reset 要求。

```mermaid
flowchart TD
    accTitle: APP_CAN_ISP_ENTRY_OnRx 的逐項判斷
    accDescr: 空指標或已有 pending 要求時立即返回；其餘依序確認 Standard ID、Data frame、Classical CAN、ID 0x487、長度 8 與完整資料。任一不符不新增要求，全部符合只記錄 tick 與 pending。
    START["APP_CAN_ISP_ENTRY_OnRx(psRxMsg, u32TickMs)"] --> GUARD{"psRxMsg == NULL<br/>或已有 reset pending？"}
    GUARD -- 是 --> RETURN["返回<br/>不新增或更新 reset 要求"]
    GUARD -- 否 --> SID{"eIdType == eCANFD_SID？"}
    SID -- 否 --> RETURN
    SID -- 是 --> DATA{"eFrmType == eCANFD_DATA_FRM？"}
    DATA -- 否 --> RETURN
    DATA -- 是 --> CLASSIC{"bFDFormat == 0？"}
    CLASSIC -- 否 --> RETURN
    CLASSIC -- 是 --> ID{"u32Id == 0x487？"}
    ID -- 否 --> RETURN
    ID -- 是 --> LENGTH{"u32DLC == 8？"}
    LENGTH -- 否 --> RETURN
    LENGTH -- 是 --> MATCH{"8 bytes 完整等於<br/>00 00 00 B1 00 00 00 00？"}
    MATCH -- 否 --> RETURN
    MATCH -- 是 --> PENDING["記錄 u32TickMs<br/>設定 s_u8ResetPending = 1"]
    PENDING --> WAIT["返回主迴圈<br/>由 Process() 等待延遲到期再 reset"]
```

上述表格與判斷圖屬於 **APP 的 entry observer**。

- **原始 BSP `ISP_CAN` boot code** 收到 `B1` 後讀取 PDID，並以 `0x784` 回覆。
- Boot 不會因為收到 `B1` 而呼叫這個 APP reset 流程。
- APROM 空白、僅執行 LDROM 時，不會執行上述 APP 模組。

## Nu-Link2-Pro 設定

Nu-Link2-Pro 必須切換為 ISP bridge mode：

1. 將 Nu-Link2-Pro 連接至電腦。
2. 開啟裝置磁碟中的 `NU_CFG.TXT`。
3. 將設定改為：

   ```text
   BRIDGE-MODE=2
   ```

4. 儲存後重新插拔 Nu-Link2-Pro，使設定生效。
5. 啟動 Nuvoton NuMicro ISP Programming Tool，Connection Interface 選擇 `CAN`。

![Nu-Link2-Pro bridge mode 2 設定](NULINK_PRO_2_bridge.jpg)

- 上圖的 Nu-Link2-Pro 以 `NuMicro MCU` USB 磁碟出現。
- 開啟根目錄的 `NU_CFG.TXT`，在 `[Interface Configuration]` 區段確認 `BRIDGE-MODE=2`。
- 圖中的 `POWER-MODE=2` 是 target I/O voltage 設定，與 ISP bridge mode 不同。
- `POWER-MODE` 應依實際 target board 的電壓需求設定。

Bridge mode 2 會啟用供 ISP Tool 使用的 HID ISP bridge，支援包含 CAN 在內的 ISP 通訊介面。

設定方式與 mode 定義請參考 [Nu-Link2-Pro 官方使用說明](https://github.com/OpenNuvoton/Nuvoton_Tools/blob/master/Documents/Nu-Link2_Nu-Link3_User_Manual/docs/01_overview/01_nu-link2-pro.md)。

## 初次燒錄

初次建立裝置時，使用 ICP Tool 完成 LDROM 與 Config 設定：

1. 開啟並建置 `SampleCode/Template/ISP_CAN/KEIL/ISP_CAN.uvprojx`。
2. 確認 ISP_CAN linker 的 R/O Base 為 `0x00100000`。
3. 使用 ICP Tool 將 ISP_CAN image 燒錄至 LDROM。
4. 將 Config 設為 `Boot from LDROM w/ IAP`。
5. 開啟並建置 `SampleCode/Template/AP/KEIL/Template.uvprojx`。
6. 使用 ISP Tool 的 CAN 介面連線，將 AP image 更新至 APROM。

![ICP Tool LDROM 與 Config 初次燒錄設定](icp_tool.jpg)

ICP Tool 圖中標示項目如下：

| 編號 | 操作 |
| --- | --- |
| 1 | 使用 Nu-Link2-Pro 連接 target MCU，並確認 Part No. 正確。 |
| 2 | 按下 `LDROM`，載入由 `ISP_CAN` target 產生的 image。 |
| 3 | 按下 Config Bits 的 `Setting` 開啟 Chip Settings。 |
| 4 | Chip Booting Selection 選擇 `LDROM with IAP`。 |
| 5 | Programming 勾選 `LDROM` 與 `Config`。 |
| 6 | 確認設定後按下 `Start`，將 ISP_CAN 與 Config 寫入 target MCU。 |

首次燒錄完成後，MCU reset 會先由 `0x00100000` 的 LDROM ISP_CAN 啟動，再依 CAN ISP 流程更新或執行 APROM。

![ISP Tool CAN 介面與 APROM 更新設定](isp_tool_can_interface_public.png)

圖中標示項目如下：

| 編號 | 操作 |
| --- | --- |
| 1 | Connection Interface 選擇 `CAN`。 |
| 2 | 按下 Connect 後顯示 `Waiting for device connection`。<br>按鈕會暫時顯示為 `Stop check`。 |
| 3 | 按下 `APROM` 並載入要更新的 APROM image。 |
| 4 | Programming 勾選 `APROM`。<br>更新後需直接執行新程式時，可同時勾選 `Reset and Run`。 |
| 5 | CAN ISP 完成連線後，`Start` 會變為可操作，按下後開始燒錄。 |

AP linker 起始位址維持 `0x00000000`。

本範例不依賴 APROM checksum 決定是否停留在 boot loader。

## 後續更新

裝置已有 APROM 程式時，操作順序如下：

1. Nu-Link2-Pro 保持 `BRIDGE-MODE=2`，CANH、CANL 與 GND 正確連接至 target board。
2. ISP Tool 選擇 CAN，按下 `Connect`。
3. APROM 偵測 `0x487/B1` 連線要求並開始計時；主程式在此期間仍可執行既有工作。
4. 延遲到期後 MCU reset，並由 LDROM 啟動。
5. LDROM 的 BSP `ISP_CAN` 接收 ISP Tool 下一次連線要求，ISP Tool 完成連線。
6. 選擇 APROM image 並執行更新。

![ISP Tool 完成 CAN 連線](isp_tool_after_connect_public.png)

- 連線成功後，Status 顯示 `Connected` 並列出 M2A23 Part No.。
- `Start` 按鈕會變為可操作。
- 圖中的 APROM image 為 64 KB，包含位於 `0x0FFFC` 的 CRC32。

若 reset 與 ISP Tool 的重送時點未銜接，APROM 可在下一次 `0x487/B1` 要求重新啟動相同流程，不需在主迴圈加入數秒的 blocking delay。

## 模組 API

`app_can_isp_entry.c/.h` 提供三個移植介面：

| API | 用途 |
| --- | --- |
| `APP_CAN_ISP_ENTRY_Init()` | CAN driver 傳入保留且未被其他功能使用的 Standard ID filter index。<br>設定 `0x487` exact-match filter，並清除模組狀態。 |
| `APP_CAN_ISP_ENTRY_OnRx()` | 觀察已成功讀出的 CAN frame，完整比對 ID、frame type、DLC 與 8-byte data。 |
| `APP_CAN_ISP_ENTRY_Process()` | 在主迴圈執行非阻塞計時，時間到後解鎖 protected register 並重置 MCU。 |

模組只記錄事件與執行 reset，不會改寫既有 CAN frame parser，也不會主動送出 ISP response。

## 移植方式

### 1. 複製模組

將以下檔案複製至目標 APROM 專案，並把 `.c` 加入 IDE project：

```text
app_can_isp_entry.c
app_can_isp_entry.h
```

### 2. 在既有 SID filters 完成後加入 exact filter

`APP_CAN_ISP_ENTRY_Init()` 的呼叫位置需符合：

- 在 `CANFD_Open()` 之後。
- 在最後一次可能寫入同一 slot 的 application filter 設定之後。
- 在 RX interrupt 與 Normal mode 啟用之前。
- `CANFD_SetGFC()` 不會改寫 SID filter table，可放在 ISP entry filter 的前面或後面。

`CAN_APP_ISP_ENTRY_SID_FILTER_INDEX` 是保留的 **Standard ID filter table 索引**，不是 CAN ID。

- CAN driver 指定未被其他功能使用的 slot。
- 不能假設每個專案的 index `0` 都空閒。

#### 範例 A：本專案實際流程，使用 index 0

目前 [drv_can_fd.c](SampleCode/Template/AP/drv_can_fd.c) 沒有其他 application SID filter，也沒有直接呼叫 `CANFD_SetSIDFltr()`。

- 保留 index `0`，設定 `CAN_APP_ISP_ENTRY_SID_FILTER_INDEX = 0U`。
- `APP_CAN_ISP_ENTRY_Init()` 內部呼叫 `CANFD_SetSIDFltr()`，安裝 `0x487` exact filter。

以下為現行 `CAN_Init()` 相關段落，既有 bitrate、mode 與 log 程式省略：

```c
#define CAN_APP_ISP_ENTRY_SID_FILTER_INDEX (0U)

/* CAN_Init() excerpts; existing configuration and log code is omitted. */
CANFD_Open(CANFD0, &sCANFD_Config);

/* Existing mode configuration and bitrate logs remain here. */
CANFD_ClearStatusFlag(CANFD0, CANFD_INT_ALL_SIGNALS);

if (APP_CAN_ISP_ENTRY_Init(CANFD0, CAN_APP_ISP_ENTRY_SID_FILTER_INDEX) == 0U)
{
    printf("CAN ISP entry filter init failed\n");
}

CANFD_SetGFC(CANFD0,
             eCANFD_ACC_NON_MATCH_FRM_RX_FIFO0,
             eCANFD_ACC_NON_MATCH_FRM_RX_FIFO1,
             1,
             1);

/* Existing CANFD_EnableInt(), NVIC_EnableIRQ() and CANFD_RunToNormal() follow. */
```

此例不需為了移植額外建立 application filter loop。

後續若加入其他 SID filters，需重新分配保留 index，並維持上述初始化順序。

#### 範例 B：已有 application filter loop，保留下一個 index

此為通用移植範例，並非本專案目前的 `CAN_Init()` 內容。

- 假設三個 application filters 連續使用 index `0`、`1`、`2`。
- 定義 `CAN_APP_ISP_ENTRY_SID_FILTER_INDEX = 3U`，ISP entry 使用 index `3`。
- `au32ApplicationFilter[]` 須提供對應的三筆既有 filter 設定。

```c
#define CAN_APP_ISP_ENTRY_SID_FILTER_INDEX (3U)

CANFD_Open(CANFD0, &sCANFD_Config);

/* Application filters occupy every slot before the reserved ISP slot. */
for (u8ChannelIndex = 0U;
     u8ChannelIndex < (uint8_t)CAN_APP_ISP_ENTRY_SID_FILTER_INDEX;
     u8ChannelIndex++)
{
    CANFD_SetSIDFltr(CANFD0,
                     (uint32_t)u8ChannelIndex,
                     au32ApplicationFilter[u8ChannelIndex]);
}

if (APP_CAN_ISP_ENTRY_Init(CANFD0, CAN_APP_ISP_ENTRY_SID_FILTER_INDEX) == 0U)
{
    printf("CAN ISP entry filter init failed\n");
}

CANFD_SetGFC(CANFD0,
             eCANFD_REJ_NON_MATCH_FRM,
             eCANFD_REJ_NON_MATCH_FRM,
             1U,
             1U);
```

- 本例的 application filters 連續佔用 `0..N-1`，保留 index 才同時等於既有 filter 數量 `N`。
- 非連續配置不能直接將保留 index 當成 loop 次數。
- 若四個 application filters 使用 `0..3`，則改為 `4U`，並提供四筆 filter 設定。

此通用範例的 GFC 採 reject non-matching frame，與範例 A 的全收策略不同。

移植時保留目標專案原有的 GFC 接收政策，不需因加入 ISP entry 而一併改為 reject。

常見範本的 index 選擇如下：

| 既有 filter 架構 | `CAN_APP_ISP_ENTRY_SID_FILTER_INDEX` | 呼叫位置 |
| --- | --- | --- |
| driver 沒有其他 application SID filter（範例 A） | `0U` | `CANFD_Open()` 後、RX interrupt 前 |
| 固定使用 index `0`，包含 compile-time enable/disable 分支 | 保留 `1U` | 整個條件式 filter/GFC 區塊後、RX interrupt 前 |
| loop 連續使用 `0..N-1` | `N`。<br>例如三筆用 `3U`、四筆用 `4U`。 | loop 結束後、RX interrupt 前 |
| 非連續或由多個模組配置 | 由 CAN driver 明確保留的空 slot | 最後一次可能寫入該 slot 的程式之後 |

即使某個 compile-time 分支目前未啟用既有 filter，也應保留同一個 ISP entry slot，避免切換設定後發生 index 衝突。

範例 A 與 B 是不同配置，移植時擇一套用，不同時保留兩個 define。

`APP_CAN_ISP_ENTRY_Init()` 的設定與檢查：

- 使用 Standard ID mask `0x7FF`，讓指定 filter element 精確匹配 `0x487`。
- 匹配的 frame 導向 RX FIFO0。
- 讀取 `CANFD_SIDFC.LSS`，驗證 index 是否落在已配置的 Standard ID filter table 內。
- 若 table 沒有空間，回傳 `0U`。

保留 slot 與容量需符合下列條件：

- 不可在 `APP_CAN_ISP_ENTRY_Init()` 之後，再讓 loop 或固定 index 設定寫入同一 slot，否則會覆蓋 `0x487` filter。
- 預設 BSP configuration 配置 12 個 Standard ID filter elements，有效 index 為 `0..11`。
- 實際容量仍以專案的 `sElemSize.u32SIDFC` 與既有占用情形為準。

若既有 filters 已佔用全部 12 個 slots：

- 不能直接指定 `12U`。
- 可在 `CANFD_Open()` 前調整 `sElemSize.u32SIDFC`，並確認 Message RAM 容量。
- 或重新分配空 slot。
- `APP_CAN_ISP_ENTRY_Init()` 不會自動增加 filter table 容量。

Global Filter Configuration 的影響：

- 若仍接受所有 non-matching frame，新增 exact filter 不會阻擋其他既有 CAN ID。
- 若設定為 reject non-matching frame，此 filter 可確保 `0x487` 被硬體接收。

### 3. 在成功讀取 RX frame 後加入 observer

在 `CANFD_ReadRxFifoMsg()` 回傳非 empty 後、既有 parser 或清除 RX buffer 之前呼叫：

```c
u32RxResult = CANFD_ReadRxFifoMsg(CANFD0, 0, &g_sRxMsgFrame);
if (u32RxResult != eCANFD_RECEIVE_EMPTY)
{
    APP_CAN_ISP_ENTRY_OnRx(&g_sRxMsgFrame, u32TickMs);
    CAN_PrintRxMessage(0, &g_sRxMsgFrame);
    CAN_ParseRxMessage(&g_sRxMsgFrame);
}
```

若專案同時使用 RX FIFO0 與 RX FIFO1，兩個成功讀取路徑都可加入 observer。

函式會自行排除 Extended ID、remote frame、CAN FD frame、非 8-byte frame 及資料不符的 frame。

本專案的實際接點如下：

- 兩個 observer 都位於 `drv_can_fd.c` 的 `CAN_Process()`。
- 呼叫位置在 `CAN_PrintRxMessage()` 與 `CAN_ParseRxMessage()` 前。
- 保留既有 CAN parser 流程。

### 4. 在主迴圈加入 service

在既有 `CAN_Process()` 後呼叫：

```c
while (1)
{
    u32TickMs = APP_GetTickMs();
    CAN_Process(u32TickMs);
    APP_CAN_ISP_ENTRY_Process(u32TickMs);
}
```

`u32TickMs` 必須是單調遞增的 1 ms tick。

模組使用 unsigned subtraction，比較方式可容許 32-bit tick rollover。

上例的 `APP_GetTickMs()` 代表目標專案的 1 ms tick API。

本專案在 `main.c` 的 `loop()` 依序呼叫：

1. `CAN_Process(get_tick())`。
2. `APP_CAN_ISP_ENTRY_Process(get_tick())`。

本專案使用既有 `get_tick()`，不需另外新增 `APP_GetTickMs()`。

### 5. 確認 boot 設定

- ISP_CAN 位址：`0x00100000`。
- APROM 位址：`0x00000000`。
- Config：`Boot from LDROM w/ IAP`。
- LDROM：使用**原始 BSP `ISP_CAN`**，APP entry 功能不加入 boot code。

## 範例腳位與通訊設定

Debug UART 由 `main.c` 的 `APP_DEBUG_UART_SELECT` 選擇，baud rate 固定為 115200 bps：

| `APP_DEBUG_UART_SELECT` | 適用板子 | UART | RXD | TXD |
| --- | --- | --- | --- | --- |
| `APP_DEBUG_UART_CUSTOM_PCB` | Custom PCB（預設） | UART1 | PB.6 | PB.7 |
| `APP_DEBUG_UART_M2A23_EVB` | M2A23 EVB | UART0 | PB.12 | PB.13 |

程式內預設設定如下，也可由 Keil compiler define 覆寫：

```c
#define APP_DEBUG_UART_SELECT APP_DEBUG_UART_CUSTOM_PCB
```

- CANFD0：PC.4 RXD、PC.5 TXD。
- Nominal bit rate：500 kbit/s。
- Data bit rate：2 Mbit/s。
- AP 可接收 Classical CAN 與 CAN FD frame；ISP entry request 必須是 Classical CAN 8-byte frame。

## 驗證重點

- CAN analyzer 可看到 ISP Tool 週期性送出 Standard ID `0x487` 與資料 `00 00 00 B1 00 00 00 00`。
- 目前範例的 GFC 會把 non-matching Standard frame 送入 RX FIFO0。
- UART 顯示收到 `0x487` 只證明 RX observer 正常，不能單獨證明 exact filter slot 未被覆蓋。
- exact filter 驗證需確認初始化順序與 slot ownership。
- 隔離測試時可暫時 reject non-matching Standard frame，確認 `0x487` 仍可接收。
- 同時確認其他未設定 SID 不會進入 RX FIFO。
- 不完整資料、錯誤 DLC、Extended ID、CAN FD frame 或其他 CAN ID 不應觸發 reset。
- 收到正確要求後，MCU 約於 `APP_CAN_ISP_ENTRY_RESET_DELAY_MS` 到期時 reset。
- reset 後 ISP Tool 應可連線，並可更新 APROM。
- 一般 CAN RX、TX 與 Bus-Off recovery 行為不應受到影響。

![PCAN-View CAN ISP trace](PCAN_Trace.jpg)

圖中的欄位與命令：

- `0x487`：ISP Tool request。
- `0x784`：target response。
- `B1`：連線交握。
- 後續 `A2` frame：ISP 資料傳輸。
- Type `CC`：Classical CAN，frame 長度為 8 bytes。
