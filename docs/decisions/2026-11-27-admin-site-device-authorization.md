# M5 正式管理後台與裝置授權

## 狀態

accepted（2026-11-27）。已確認 P1 增加會員建立日期，P2 直接以 Rust 開發 CLI 體驗版並透過 Homebrew 發佈，允許與舊 CLI 不相容。Azure 沿用既有 replica 儲存設計。資料遷移細節、OAuth 端點與授權時間窗算法留待規格確認。進度以 [project roadmap](../project-roadmap.md#milestone-5---正式管理後台與裝置授權) 為準。

## 背景

既有 TiP 查核由標準 API 的 `/api/admin/*` 與 .NET 10 的 `shop-admin` 提供。一組靜態 Bearer token 可讀三類資料。管理員現在需要獨立帳號，並能決定哪台裝置可查哪類資料、可回溯多久。此能力屬於各店共用的管理功能，沿用現有查核口徑，可獨立於各店 storefront、DiscountRule 與 ProductService 演進。[管理查詢規格](../../spec/tip-admin-query.md) · [CLI 合約](../../spec/tip-admin-cli.md)

## 決策

| 交付階段 | 已確認的範圍 |
|---|---|
| M5-P1 | 分離 admin 部署，擴充 DB 以保存管理帳號、裝置綁定資訊及 access token 紀錄。在本階段補上商店會員的建立日期，並以既有 CLI 驗證原查詢與認證行為。 |
| M5-P2 | 管理員可登入後台並同意或拒絕裝置授權。直接開發 Rust 版 `shop-admin`，由 Homebrew 散布給教學參與者。CLI 採 OAuth Device Authorization Grant，Mac Secure Enclave 保管私鑰。上線目標為 Azure Container Apps，後台公開入口為 `https://shop.chicken-house.net/admin/`。 |

Device Flow 中，CLI 顯示驗證網址與 user code。管理員在後台登入，核對裝置、domain 與 range 後同意或拒絕。CLI 輪詢授權端取得結果。核准權限受帳號可授予的範圍約束。授權端簽發的 admin access token 效期為 **300 秒**，Admin API 在到期時即拒絕使用。[RFC 8628](https://www.rfc-editor.org/rfc/rfc8628.html#section-3)

| range 授權 | 可使用的 domain | 簽發條件 |
|---|---|---|
| 一般，7 天 | 帳號已授權的 `members`、`orders`、`checkouts` 子集 | 管理員核准該裝置與範圍 |
| elevated，3 個月 | 同樣限於已授權的 domain | 在上述授權之外，CLI 申請提升時須通過 Touch ID |

**重大決策、影響 .Core**。商店會員的建立時間由共用會員服務在首次保存時寫入。**回頭修正 Phase 1、影響 .Abstract / spec**。M5 將修訂既有管理查詢與 CLI 的合約及案例。共用 `.Abstract` 是否需要新增型別，由規格階段依跨 host 的實際需求判定。

## 影響

- **身分與儲存。** 管理帳號須與商店會員分開驗證。DB 要能查回帳號綁定的裝置、公鑰，以及每筆 token 對應的帳號、裝置、權限與效期。儲存格式可用 token 摘要或識別碼，避免保存可直接使用的 Bearer 明文。現有會員登入接受名稱後即簽發會員 token，管理權限需要獨立的身分驗證。[現行登入實作](../../src/AndrewDemo.NetConf2023.API/Controllers/LoginController.cs)
- **查詢與時間。** P1 補上 `Member.CreatedAt`，記錄首次建立商店會員的 UTC 時間，再次登入或更新會員均保留原值。舊資料缺日期時，P1 規格須明定是否有可靠來源可回填，以及無法還原時如何表示未知。P2 以此欄位限制 `members` 查詢；未知日期須有明確處理，才能避免把舊會員誤列入授權期間。`orders` 已有建立時間，`checkouts` 可依建立或結束時間查詢。range 的起算點與 3 個月的邊界算法留待規格確認。[現行時間規格](../../spec/tip-admin-query.md#篩選與分頁) · [會員首次寫入入口](../../src/AndrewDemo.NetConf2023.Core/MemberService.cs)
- **部署與資料來源。** ACA 沿用每個 replica 各自使用 `EmptyDir`、由 seed 初始化的設計，更換 replica 時允許管理帳號、裝置綁定及 token 隨示範資料重建。P1 仍須確定獨立 admin host 如何讀到同一店舖當下的資料。P2 在公開網域驗證 `/admin/` 路由及 TLS，留存承接流量的 revision、映像識別與測試結果。[ACA 部署模型](../../deploy/aca/README.md#部署模型)
- **教學發佈。** 以 coding agent 開發 Rust 客戶端，展示同一個 Admin API 可供不同語言使用。Homebrew 提供預編譯版本與安裝指令，讓參與者從安裝直接進入 Device Flow。可透過專案自己的 tap 提供 formula，實際 tap 名稱隨發佈定案。[Homebrew taps](https://docs.brew.sh/Taps) · [Homebrew 預編譯套件](https://docs.brew.sh/Bottles)

## 替代方案

使用者接受 .NET 可用於個別技術 PoC，並決定把開發與發佈的第一個可用版本都放在 Rust。P1 以既有 .NET CLI 作為重構對照，P2 直接在 Rust 版驗證 Secure Enclave 與 Touch ID。如需釐清特定 macOS 行為，可再以 .NET 作對照。[現有 CLI project](../../src/AndrewDemo.NetConf2023.AdminCLI/AndrewDemo.NetConf2023.AdminCLI.csproj) · [Microsoft SecKey](https://learn.microsoft.com/en-us/dotnet/api/security.seckey) · [Rust 金鑰參數](https://docs.rs/security-framework/latest/security_framework/key/struct.GenerateKeyOptions.html) · [Apple 金鑰保護](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)

## 後續工作

1. **P1 規格與驗收**。確認部署單位、商店資料讀取邊界及 DB schema。以新建會員、再次登入與缺日期的舊 DB 驗證建立時間及重複遷移，再對照搬移前後的三類查詢、TiP 正式／測試統計及會員身分隔離。
2. **P2 Rust CLI 實機驗收**。確認帳號登入、首次裝置綁定、撤銷與 token 續取。以 Rust 版驗證從終端機跨次取用同一把不可匯出的金鑰。升權簽章由 Touch ID 保護，伺服器核對與本次請求、已綁定裝置相符的一次性證明。規格須說明伺服器如何信任該金鑰的生物辨識政策。Touch ID 取消、不可用或證明重送時，均不得核發 elevated token。
3. **P2 體驗版發佈與上線驗收**。在具備 Touch ID 且已安裝 Homebrew 的 Mac 上，依公開安裝指令取得發佈版本，核對 `shop-admin --version`，經公開網域完成 Device Flow、一般查詢及升權查詢。另驗證授權拒絕及逾時、三個 domain 的 7 天／3 個月邊界、第 300 秒失效，以及跨 domain 查詢時的拒絕結果。同步切換既有 smoke 流程並驗證公開入口拒絕舊靜態 token。
