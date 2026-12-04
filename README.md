| Property | Value |
| --- | --- |
| Mã & Tên Tính năng | **FEAT-003-01** — Quản lý `Passes` và màn hình Tạo / Sửa Pass cho `CO` *(thuộc `FEAT-003`)* |
| Tài liệu & Trạng thái | Spec gốc `FEAT-003`: **`APPROVED (02/12/2026)`** · Task giao việc **`FEAT-003-01` (`v5` — `02/12/2026 16:23`, due `11/12/2026`)** |
| Người thực hiện & Review | **Frontend: Kiên** · **Backend: Tâm** · Review: QA, Tech Lead |
| Nhánh Dev & Tiến độ | `feat/feat-003` *(Mốc 1 đã commit [`f0e847826`](https://github.com/quangnle/scalably-membership-web) — 18 file; Mốc 2 UI đang hoàn thiện: Pass Card Figma, Create/Edit 1 màn hình, `PassesEmptyState`, trang Passes cấp Group `/community/[communityId]/passes` & `SearchableProjectFilter`; còn lại chờ API contract & BA chốt cuối)* |
| Cập nhật Báo cáo | `2026-12-04` |

# [FEAT-003-01] — ĐẦU VIỆC CỦA KIÊN (FE) & ĐỐI CHIẾU TÀI LIỆU GIAO VIỆC (`02/12/2026`)

---

## MỤC 0: TÓM TẮT ĐẦU VIỆC CỦA KIÊN, PHỐI HỢP & CÁC ĐIỂM CẦN CHỐT (`FEAT-003-01` v5)

### 0.1 Bảng Tiến độ 4 Cụm Công việc của Kiên (FE)

- **Mục tiêu (`FEAT-003-01`):** `CO` quản lý toàn bộ Pass của Group trong **1 danh sách phẳng duy nhất**, tạo/sửa Pass trên **1 màn hình** (Cấu hình + Preview + Màu + `Advanced options`), lưu Draft/Publish/List/Unlist/Xóa theo đúng quy tắc Backend, ẩn UI cũ không xóa dữ liệu, và sắp xếp `Group Settings`. **Frontend chỉ sửa UI mới sau khi có Figma duyệt và copy/translation BA duyệt.**

| Cụm việc của Kiên (`FEAT-003-01`) | Trạng thái | Đã làm (`f0e847826` + Mốc 2 UI) vs Phần còn lại |
| :--- | :---: | :--- |
| **1. Màn hình Tạo & Sửa Pass 1 trang** *(Form + Preview + Màu + `Advanced options` + Crop `1280×800`)* | 🟢 **Xong UI theo Figma (`1187`, `1188`)** | **Đã xong:** Preview lanyard (`PassCardPreview`) + mục `Pass Appearance -> Customize` mở Modal `CardAppearanceCustomizer`; gộp Tạo/Sửa thành **1 màn hình** theo Figma (mặt trước `Cover`, `Name`, `Payment Option`, `Price`, `Expiration` mặc định `No expiration date`, `Who can join`, `ProjectPicker`; gom các trường phụ vào `Advanced Options` thu gọn mặc định với `Payment Plan` và `Max Supply` mỗi mục 1 hàng, tự mở khi có lỗi validate); giữ nguyên logic crop `257.5/343`.<br>**Còn lại *(chờ BA + API Tâm)*:** Gắn lỗi API vào từng field, bỏ bước tạo ngầm `Default Project` ở FE theo contract BE, khóa trường sửa khi đã có người mua (`FEAT-004` nhúng dùng chung). |
| **2. Lưu Draft, Publish, List/Unlist, Chỉnh sửa & Xóa Pass** | 🟡 **Xong bước đầu (`f0e847826`)** | **Đã xong:** Chặn Xóa UI khi `issued > 0`, chặn Publish Paid Pass thiếu Stripe (ở Create/Edit), hiện đang dùng `ModalConfirm` 1 bấm.<br>**Còn lại *(chờ BA + Tâm + `FEAT-004`)*:** `Draft` chỉ cần Tên (vẫn lưu khi thiếu Stripe); **hỏi BA xác nhận bỏ mã 4 chữ số** (`Publish Check` 1 bấm mới là đề xuất); gắn lỗi API vào đúng từng trường thiếu; chặn Publish/List Paid Pass bị ngắt Stripe; khóa trường sửa + giải thích giá mới & lý do chặn Xóa từ Server; chuyển sang `Share` (`FEAT-004`) và bàn giao component form sửa dùng chung cho Hoàng. |
| **3. Danh sách `Passes` toàn Group, Pass Card Figma & dòng `sale quantity` cũ** | 🟢 **Xong UI & trang `/passes` cấp Group** | **Đã xong:** Tạo trang mới `/community/[communityId]/passes` dành cho `CO` (bỏ 4 tab Project, lấy toàn bộ Pass của Group qua `GET /templates?communityId=...&kind=membership`, giữ nguyên trang `/project/[id]` cho `CL`); thiết kế lại **Pass Card lanyard** (`PassLanyardHeader`, cover vuông `1:1`, Light/Dark theme theo `dataBackground`, 3 dòng thông số căn 2 đầu, nút `More` `48px` & menu nổi); Empty State `No Passes yet` + 2 thẻ hướng dẫn (`PassesEmptyState`); `SearchableProjectFilter` tải hết Project (không cắt ở `100` Project), ẩn khi `0`/`1` Project, reset khi đổi Group.<br>**Còn lại *(chờ merge/BE/BA)*:** Trỏ item `Passes` của `feat/left-menu` sang `/community/${communityId}/passes`; chốt nhãn `Private Pass` `Listed`/`Unlisted`; thêm 1 dòng `sale quantity` lịch sử trên Pass Detail cũ. |
| **4. `Group Settings` & Ẩn UI cũ giữ DB** | 🟡 **Xong phần lớn UI (`f0e847826`)** | **Đã xong:** Mở mặc định `Connected channels` #1 (`settings/index.tsx`) và ẩn UI NFT/Blockchain/Gift/Crowdfunding/`Promotion Codes` trên List/Create/Detail.<br>**Còn lại:** Dùng chung section & route `Connected channels` với `FEAT-001-01`; sắp thứ tự **`Connected channels → Edit Group → Group Privacy → Pause Group → Archive Group`**, **giữ nguyên các mục khác & `Frequency Cap` không xóa** theo Figma/BA duyệt. |

### 0.2 Phân ranh giới Phối hợp & Thứ tự Bàn giao (Theo `FEAT-003-01` v5)

#### Phối hợp giữa các task & owner (không làm trùng)
- **`FEAT-001-03`:** Đã có phần tạo/sửa Pass & preview → gộp làm **1 implementation duy nhất** trong `FEAT-003-01`, không làm 2 bản.
- **`FEAT-002-01` (Project filter):** Trước giao Hoàng → nay chuyển sang Kiên trong `FEAT-003-01` (Hoàng bàn giao phần đã làm nếu có).
- **`FEAT-001-01` (`Connected channels`):** Kiên dùng lại section & route sẵn có, không tự tạo trang cài đặt kênh mới.
- **`FEAT-004` (`Hoàng` — Pass Page / Share):** Kiên **bàn giao component form sửa dùng chung, Pass ID và route đích sau Publish** để Hoàng ghép vào `Pass Page > Settings` và tab `Share` *(chỉ 1 bên tạo Tracking Link)*.
- **`FEAT-002` (Home Guide):** Phối hợp làm mới trạng thái Guide sau khi Publish / Xóa Pass.

#### Thứ tự triển khai chuẩn (`5` bước)
1. **Bước 1:** Kiên & Tâm rà lại code sẵn có trong `FEAT-001`/`002`, nhận bàn giao Project filter từ Hoàng, và chốt API contract.
2. **Bước 2:** Trong lúc chờ **Design gửi Figma** & **BA duyệt copy/quy tắc (gồm vụ bỏ mã 4 số, `Private Pass`, sửa Pass chưa có người mua)**, Kiên chỉ khảo sát component/logic độc lập — **chưa đổi UI khi Figma phần đó chưa xác nhận**.
3. **Bước 3:** Kiên code & ghép API **cuốn chiếu từng phần với Tâm**: `Danh sách & điểm vào tạo Pass` → `Form / Preview / Advanced` → `Draft / Publish / Sửa` → `List / Unlist / Xóa` → `Settings & Ẩn UI cũ`.
4. **Bước 4:** Bàn giao form sửa & route/Pass ID sau Publish cho Hoàng (`FEAT-004`), phối hợp làm mới Guide (`FEAT-002`).
5. **Bước 5:** Tự kiểm tra `11` tiêu chí nghiệm thu của `FEAT-003-01` và bàn giao bằng chứng cho QA / Tech Lead review.

---

## PHẦN 1: TỔNG QUAN PHẠM VI, PHÂN QUYỀN & LUỒNG THAO TÁC

### 1.1 Phân quyền Truy cập (`RBAC`) & Ranh giới

| Vai trò | Phạm vi hiển thị & thao tác | Tình trạng trên `feat/feat-003` |
| --- | --- | --- |
| `CO` *(Community Owner)* | Xem Passes, Tạo/Sửa/Xóa Pass (khi `issued === 0`), cấu hình `Group Settings > Connected channels` | ✅ Đã giữ đúng scope CO cho các phần đã sửa |
| `CL` *(Community Leader)* | Giữ nguyên quyền quản lý Passes trong Project như hiện tại | ✅ Đã cô lập, không làm ảnh hưởng luồng CL |
| `CM` & `Guest` | Chỉ thấy Pass `Listed` ở phía Store | ✅ Không thay đổi |

### 1.2 Sơ đồ Luồng Thao tác (`CO`)

```mermaid
flowchart LR
    Menu["CO vào Project / Passes"] --> CreateEntry["✅ Bấm Create Pass (bỏ chọn Pass/Gift)"]
    CreateEntry --> Form["✅ Màn Create Pass: Form trái + Preview phải"]
    Form --> LineCheck["✅ Banner nhắc nếu chưa nối LINE -> Connected channels"]
    Form --> PriceCheck["✅ Giá JPY số nguyên + cảnh báo/chặn Publish nếu thiếu Stripe"]
    Form --> Crop["✅ Cửa sổ Crop ảnh (nút Save gọn trong 1280x800)"]
    Form --> CheckValid{"✅ Đủ tên, giá, Cover image?"}
    CheckValid -- "Thiếu" --> ScrollErr["✅ Báo rõ trường thiếu + tự cuộn tới lỗi đầu tiên"]
    CheckValid -- "Đủ" --> Confirm1["🟡 Publish Check 1 bấm (chờ BA chốt bỏ mã 4 số)"]
    Confirm1 --> Detail["✅ Pass Detail: Ẩn NFT/Gift/Crowdfunding/PromoCodes + Khóa Delete nếu issued > 0"]
    Detail -. "Chờ FEAT-004" .-> Share["🔲 Redirect thẳng sang Pass Page > Tab Share"]
    Settings["CO bấm Group Settings"] --> Channels["✅ Mở mặc định #1: Connected channels (LINE / Email)"]
```

---

## PHẦN 2: ĐỐI CHIẾU CHI TIẾT TỪNG MÀN HÌNH & ẢNH TRƯỚC / SAU (`1280×800`)

### 2.1 Trang `Group Settings` — Đưa `Connected channels` lên vị trí #1 (`FEAT-003-01`)

- **File sửa:** `settings/index.tsx`
- **Thay đổi:** Đổi tab mặc định & fallback từ `alias` sang `channelConnection`; sắp xếp sidebar hiện tại: `1. Channel Connection` → `2. Login/Register Requirement` → `3. Group Alias` → `4. Analytics & Tracking` → `5. Frequency Cap (Weekly Limit)`.
- **Còn chưa làm (`FEAT-003-01`):** Dùng chung section & route `Connected channels` với `FEAT-001-01`; sắp thứ tự `Connected channels → Edit Group → Group Privacy → Pause Group → Archive Group` (vẫn giữ các mục khác & `Frequency Cap`, không xóa mục nào) theo Figma/BA duyệt.

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Group Settings (`Connected channels` #1)**<br>http://192.168.1.30:3000/en/community/184/settings | ![Before Group Settings](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-1-settings.png) | ![After Group Settings](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-1-settings.png) |

---

### 2.2 Danh sách `Passes` — Ẩn `Gift` / `Crowdfunding` / `On Blockchain` & Khóa Xóa hàng loạt (`DEC-08`, `DEC-06`, `BR-04`, `BR-05`)

- **File sửa:** `project/index.tsx`, `Project-Item-Card/index.tsx`, `Project-Filter-Item/index.tsx`, `pages/.../project/index.tsx`
- **Thay đổi:**
  - Ẩn tab `Gift` & `Crowdfunding` của CO; ẩn badge `On Blockchain`, lọc & nút bulk `Publish on Blockchain`.
  - Bỏ modal trung gian chọn *Pass or Gift* khi bấm Tạo Pass (http://192.168.1.30:3000/en/community/184/project).
  - Khóa Xóa hàng loạt khi có Pass đã phát hành (`issued > 0`) và thay xác nhận bulk Save as Final sang 1-click confirm (`ModalConfirm`).
- **Còn chưa làm (`DEC-01`, `DEC-02`, `DEC-06`):** Gom danh sách Passes cấp Group phẳng (khi `>= 2` Projects hiện bộ lọc & nhãn Project chữ nhỏ), check thêm `ordersCount > 0` khi Xóa, tự động `Listed` sau Publish (trừ `Private Pass`), Empty State 4 yếu tố (`FEAT-001`), tách `Store > Listed Passes`.

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Tab & Card Passes List**<br>http://192.168.1.30:3000/en/community/184/project/332?kind=membership | ![Before Passes List](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-2-passes-list.png) | ![After Passes List](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-2-passes-list.png) |
| **Chặn Xóa hàng loạt Pass đã phát hành (`Issued: 5`)**<br>http://192.168.1.30:3000/en/community/184/project/332?kind=membership | ![Before List Bulk Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-4-list-delete-guard.png) | ![After List Bulk Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-4-list-delete-guard.png) |

---

### 2.3 Màn hình `Create / Edit Pass` — Preview phải, `Max Supply = No Limit`, `Who can join`, Validate Cover, Crop `1280×800`, `ProjectPicker`, LINE & Giá JPY

- **File sửa:** `create/index.tsx`, `edit/index.tsx`, `ProjectPicker.tsx`, `validation.ts`, `MemberCardTypeRadio/index.tsx`, `useImageCropUploadQueue.tsx`, `en/common.json`, `ja/common.json`, `types.d.ts`

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Đổi `Pass Preview` sang cột phải & `Max Supply = No Limit`** *(cũng áp dụng cho Edit: `/membership/edit/1166`)*<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | ![Before Create Pass Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-3a-create-pass-top.png) | ![After Create Pass Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-3a-create-pass-top.png) |
| **Đổi nhãn `Who can join`, Listing `No Limit` & bỏ chữ `"NFTs"`**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | ![Before Create Pass Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-3b-create-pass-lower.png) | ![After Create Pass Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-3b-create-pass-lower.png) |
| **Validate thiếu Ảnh bìa / trường bắt buộc & tự cuộn tới lỗi đầu tiên**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | ![Before Validation](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-4-create-validation.png) | ![After Validation](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-4-create-validation.png) |
| **Fix modal Crop ảnh — nút `Cancel` / `Save` gọn trong `1280×800`**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | ![Before Crop Modal](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-5-crop-modal.png) | ![After Crop Modal](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-5-crop-modal.png) |
| **Dropdown `ProjectPicker` (ẩn `+ Create Custom Project`, Group `184` ≥ 2 Projects)**<br>http://192.168.1.30:3000/en/community/184/membership/create | ![Before ProjectPicker](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-1-project-picker.png) | ![After ProjectPicker](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-1-project-picker.png) |
| **Banner nhắc chưa nối LINE (Group `231`, trỏ tới `?tab=channelConnection`)**<br>http://192.168.1.30:3000/en/community/231/membership/create | ![Before LINE Banner](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-1b-line-banner.png) | ![After LINE Banner](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-1b-line-banner.png) |
| **Input giá `¥` JPY số nguyên (`Paid Access`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | ![Before Paid Price](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-2-paid-price.png) | ![After Paid Price](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-2-paid-price.png) |
| **Chặn Publish Paid Pass thiếu Stripe *(vẫn cho `Save Draft`)***<br>http://192.168.1.30:3000/setting?settingTab=sellerSettings | Không chặn / không hiện nhắc cài thanh toán trước khi Publish | Chặn Publish Paid Pass khi chưa nối Stripe, giữ `Save Draft` & hiện link tới Seller Settings *(chưa chụp ảnh vì Group `184` đã nối Stripe)* |
| **Bỏ mã xác nhận 4 chữ số (`Q-02`) khi Publish**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/create | Hiện modal nhập 4 chữ số (`Saving as Final`) | Thay bằng `ModalConfirm` 1 bấm ở Create / Detail / Edit / Bulk List *(giữ xác nhận khi Delete)* |

- **Hạng mục còn lại theo `FEAT-003-01` v5:**
  - 🔲 **Gộp 1 màn hình + `Advanced options`:** Mặt trước chỉ giữ **5 trường cốt lõi** (`Tên`, `Miễn phí/Có phí + Giá ¥`, `Who can join`, `Ảnh bìa`, `Expiration`), kéo bộ chọn màu/preview vào 1 màn hình theo Figma, gom trường phụ vào khối thu gọn `Advanced options`, **giữ nguyên state form khi đóng/mở Advanced, đổi ảnh hoặc API lỗi**, không reset field ẩn khi sửa Pass cũ, và bỏ bước tạo `Default Project` phía FE.
  - 🔲 **Lưu Draft / Publish / Sửa / Xóa (`Tâm` + `BA`):** Hỏi BA chốt chính thức bỏ mã 4 số (`Publish Check` 1 bấm); gắn lỗi API vào đúng từng trường; khóa sửa trường + giải thích giá mới & kiểm tra Xóa theo contract Backend; hiện 1 dòng `sale quantity` lịch sử cho Pass cũ.

---

### 2.4 Trang Chi tiết Pass (`Pass Detail`) — Ẩn UI NFT / Blockchain / Gift / Crowdfunding / Promotion Codes & Chặn Xóa Pass đã phát hành (`FEAT-003-01`)

- **File sửa:** `detail/index.tsx`, `detail/info.tsx`, `detail/card.tsx`, `modal-change-type.tsx`

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Header & Cột phải (`Gift Now`, `Publish on Blockchain`, `Promotion Codes`, `Who can join`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6a-pass-detail-top.png) | ![After Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6a-pass-detail-top.png) |
| **`Listing Details` (`Gifted`, `Gift History`, `Crowdfunding Event`, `Blockchain Data`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6b-pass-detail-lower.png) | ![After Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6b-pass-detail-lower.png) |
| **Chặn Xóa Pass khi đã phát hành (`Issued: 5`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-3-detail-delete-guard.png) | ![After Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-3-detail-delete-guard.png) |

### 2.5 Mốc 2 (UI mới theo Figma `FEAT-003` — Pass Card, Create/Edit 1 màn hình & Trang Passes cấp Group cho `CO`)

- **Figma tham chiếu:** `ScalablyMembership--dev3-` (`FEAT-003`: `MacBook Pro 16" - 1159`, `1187`, `1188`, `1189`, `1176`, `1191`, `Frame 1707481254`, `Passes - Empty`).
- **Thay đổi đã làm trên working tree `feat/feat-003`:**
  1. **Thẻ Pass lanyard & Preview dùng chung** (`PassCardVisuals.tsx`, `PassAppearanceSidebar.tsx`, `Project-Item-Card/index.tsx`, `project/index.tsx`):
     - Thẻ **Passes List (`1159`)**: đục lỗ dây đeo `PassLanyardHeader`, khung ảnh vuông `1:1` (giữ nguyên logic & tỉ lệ crop hiện tại `useImageCropUploadQueue.tsx`), badge trạng thái 1 pill góc dưới phải, tên & giá (`taxMode="hidden"`, không kèm dòng `(Tax ...)` dưới giá), 3 dòng thông số căn 2 đầu (`Max Supply`, `Stock in Store`, `Issued`), nút `More` cao `48px` & menu nổi, hỗ trợ Light/Dark Theme theo `dataBackground`, lưới 4 cột `gap-6`.
     - Thẻ **Preview Create/Edit (`1187`)**: khung ảnh đứng `aspect-[256/343]` khớp tỉ lệ crop hiện tại, nhãn thuế hiển thị **inline** cạnh giá (`taxMode="inline"`), kèm mục `Pass Appearance -> Customize` mở Modal `CardAppearanceCustomizer` (`1191` / `Frame 1707481254`).
  2. **Create / Edit Pass 1 màn hình** (`create/index.tsx`, `edit/index.tsx`, `CoverImageUploader.tsx`):
     - Gộp Cấu hình + Preview + Tùy biến giao diện thành **1 màn hình** (ẩn stepper Step 1/Step 2).
     - Mặt trước giữ `Member Pass Cover` (`256×343px`) + `Name of Pass` + `Payment Option` + `Price` + `Expiration` (`No expiration date` mặc định tick ở Create, `activatedAt` mặc định ngày hiện tại) + `Who can join` + `ProjectPicker` (tự động ẩn khi `<= 1` project theo Figma `1176`); khi Paid Pass chưa nối Stripe hiện banner đỏ `Connect Your Stripe Account` ở đầu trang & khóa nút `Publish` (`Save as Draft` vẫn bật theo Figma `1189`).
     - Gom các trường phụ vào accordion `Advanced Options` đóng mặc định (`Payment Plan` và `Max Supply` tách mỗi mục 1 hàng, tự mở nếu có lỗi validate).
  3. **Trang thêm mới `Passes` cấp Group cho `CO`** (`src/pages/community/[communityId]/passes/index.tsx`, `src/modules/passes/index.tsx`, `PassesEmptyState.tsx`, `SearchableProjectFilter.tsx`):
     - Mở phẳng toàn bộ Pass của Group qua `GET /templates?communityId=...&kind=membership` (không đi qua Project trước; giữ nguyên trang Project cũ `/project/[id]` cho `CL`).
     - Empty state `No Passes yet` + nút **Create Your First Pass** + 2 thẻ **What members will see** / **What you'll need**.
     - `SearchableProjectFilter` tải đủ mọi trang Project (không cắt ở `100` Project), chỉ hiện khi `>= 2` Projects, hiển thị tên Project trên từng thẻ Pass và reset khi đổi Group.

---

## PHẦN 3: MA TRẬN QUY TẮC & KIỂM TRA KỸ THUẬT (`FEAT-003-01` v5)

### 3.1 Ma trận Quy tắc Triển khai của Kiên (`FEAT-003-01` v5)

| Mã Rule | Nội dung theo `FEAT-003-01` v5 | Trạng thái triển khai |
| :-: | :--- | :---: |
| **`BR-01`** | Danh sách `Passes` cấp Group phẳng (kể cả Pass chưa gắn Project); `0`/`1` Project ẩn; `>= 2` Projects hiện filter có tìm kiếm (không cắt ở `100` Project) & nhãn Project; không bắt chọn/tạo `Default Project` khi tạo | 🟡 **Xong `ProjectPicker` bước đầu (`create`)** *(còn nhận Project filter từ Hoàng `FEAT-002-01`, gỡ cắt `100` Project, bỏ bước tạo ngầm `Default Project` ở FE theo contract BE)* |
| **`BR-02`** | `Draft` chỉ cần Tên (không check Stripe); `Free Pass` không check Stripe hoặc chưa nối LINE; `Paid Pass` check Stripe khi `Publish`/`List`; Crop `Save` gọn `1280×800`; hỏi BA chốt bỏ mã 4 số (`Publish Check` 1 bấm) | 🟡 **Xong validate, `¥`, Crop, check Stripe Publish Paid Pass & `ModalConfirm` 1 bấm** *(còn hỏi BA chốt mã 4 số, gắn lỗi API theo field, gộp 1 trang + `Advanced options` theo Figma)* |
| **`BR-03`** | Publish xong tự `Listed` (`Private Pass` không hiện trên Store — chờ BA chốt nhãn Listed/Unlisted) và chuyển sang `Share` (`FEAT-004`); Pass cũ có `sale quantity` riêng giữ giá trị cũ & hiện 1 dòng trên trang Pass | 🔲 **Chưa làm** *(chờ contract Tâm + bàn giao route/Pass ID cho Hoàng `FEAT-004` + Figma vị trí `sale quantity` cũ)* |
| **`BR-04`** | Xóa Pass đã Publish chỉ khi `0` người nhận & `0` đơn hàng (check lại ở Server, chặn trả lý do; có người giữ/đơn hàng chỉ còn `Unlist`); Pass có người mua khóa `Free↔Paid`/`1 lần↔Định kỳ`/`Activation`/`Expiration` & giải thích đổi giá chỉ áp người mua mới *(chờ BA+Tâm chốt ma trận chưa có người mua)* | 🟡 **Xong chặn Xóa UI (`issued > 0`)** *(còn gắn contract khóa trường Sửa & lý do chặn Xóa từ Tâm)* |
| **`BR-05`** | Ẩn UI NFT/WAX/Blockchain/Gift/Crowdfunding/`Promotion Codes` trong phạm vi Pass mà **không xóa model/DB** (giữ nguyên luồng `CL`) | ✅ **Đã xong phần hiển thị** *(rà lại lần cuối theo list BA/Design duyệt)* |
| **`BR-06`** | `Group Settings`: `Connected channels → Edit Group → Group Privacy → Pause Group → Archive Group`; **giữ các mục cài đặt khác & `Frequency Cap` không xóa**; Home/Tạo Pass/DM dùng chung route `Connected channels` (`FEAT-001-01`) | 🟡 **Xong mở mặc định `Connected channels` #1** *(chờ Figma đầy đủ để sắp xếp toàn trang Settings)* |

### 3.2 Kết quả Kiểm tra Kỹ thuật trên `feat/feat-003` (`commit f0e847826` + Mốc 2 UI)

- **Kiểm tra sau khi commit mốc 1 (`f0e847826` — `18` file):**
  - [x] `npx tsc --noEmit`: **0 lỗi** (exit code `0`)
  - [x] `npx eslint` trên 16 file TS/TSX đã sửa: **0 errors** (`8` warnings `react-hooks/exhaustive-deps` có sẵn) + JSON valid (`en/common.json`, `ja/common.json`)
  - [x] Chụp ảnh đối chiếu Trước / Sau ở viewport `1280×800`: **13 cặp ảnh Before/After** *(riêng case thiếu Stripe chưa kích hoạt trực tiếp trên ảnh vì Community `184` đã cài Stripe sẵn)*
- **Kiểm tra sau Mốc 2 UI (`2026-12-04` — Pass Card, Create/Edit 1 màn hình & Trang `/passes`):**
  - [x] `npx tsc --noEmit`: **0 lỗi** (`TSC_EXIT=0`)
  - [x] `npx eslint` trên toàn bộ file mới/cập nhật (`PassCardVisuals.tsx`, `PassAppearanceSidebar.tsx`, `PassesEmptyState.tsx`, `SearchableProjectFilter.tsx`, `Project-Item-Card/index.tsx`, `CoverImageUploader.tsx`, `project/index.tsx`, `passes/index.tsx`, `pages/community/[communityId]/passes/index.tsx`, `create/index.tsx`, `edit/index.tsx`): **0 errors** (`LINT_EXIT=0`) + JSON valid (`en/common.json`, `ja/common.json`)
  - [x] Kiểm tra route trang mới `/en/community/184/passes` trên LAN: phản hồi **HTTP `200`**
- **Hạng mục ngoài phạm vi `FEAT-003-01` (không tự làm trong task này):**
  - Xây mới Left Menu / Home / quyền Project (`FEAT-001` / `002` — chỉ tích hợp phần giao nhau); `Pass Page` 4 tab, tự sinh Tracking Link mặc định, QR, `Members` (`FEAT-004`); Join Flow & `My Passes` Member (`FEAT-005`); `Store` / `Offer ID` (`FEAT-006`).
  - Chuyển Pass/Item giữa Project (Milestone 2); đổi chính sách/chuyển Subscription khách đang dùng sang điều kiện mới; xóa dữ liệu legacy hoặc xây UI `CL` mới.

---

## PHẦN 4: BẢNG XIN FIGMA (DESIGN), COPY (BA) & API / CONTRACT (TÂM, HOÀNG) CHO KIÊN

> Phần này bám sát danh sách bàn giao trong **`FEAT-003-01` (v5)**: mỗi dòng tương ứng đúng 1 điểm Kiên cần nhận từ **Design**, **BA**, **Tâm (Backend)** hoặc **Hoàng (`FEAT-002-01` / `FEAT-004`)**. Các bên có thể điền trực tiếp link Figma / Endpoint / câu trả lời rồi bấm **Copy tất cả đã điền** hoặc **Copy link kèm dữ liệu** gửi lại cho Kiên.

### 4.1 Xin Figma (Design) & Xin Chốt / Bộ Copy (BA)

| Hạng mục cần Figma | Chi tiết cần Design thiết kế / BA chốt cho Kiên | Màn hình liên quan |
| :--- | :--- | :--- |
| **Form Tạo / Sửa Pass hợp nhất + `Advanced options` *(Desktop & Mobile Admin Mode)*** | ✅ **Đã có Figma (`1187`, `1188`) & đã lên UI 1 màn hình.** Còn chờ BA/Tâm chốt: khóa trường khi có người mua, vị trí báo lỗi API theo từng trường & trạng thái `loading/error/success` từ Server *(dùng chung form Sửa này cho `Pass Page > Settings` của `FEAT-004`)*. | [Mở Create Pass](http://192.168.1.30:3000/en/community/184/membership/create) |
| **Modal `Crop ảnh` gọn ở `1280×800` & màn nhỏ** | ✅ Giữ nguyên logic & tỉ lệ crop hiện tại (`257.5/343`) theo xác nhận team, nút `Save` gọn trong `1280×800`; còn chờ kiểm tra thêm trên màn hình nhỏ. | [Mở Create Pass](http://192.168.1.30:3000/en/community/184/membership/create) |
| **Danh sách `Passes` phẳng + `Project filter` + Dòng `sale quantity` cũ** | ✅ **Đã có Figma (`1159`, `Passes - Empty`) & đã tạo trang `/passes` + Pass Card + `SearchableProjectFilter` + `PassesEmptyState`.** Còn chờ: chốt hiển thị `Private Pass` (`Listed`/`Unlisted`) và vị trí/kiểu trình bày 1 dòng `sale quantity` lịch sử trên trang Pass *(phối hợp với `FEAT-004`)*. | [Mở Passes List (CO)](http://192.168.1.30:3000/en/community/184/passes) |
| **Bố cục đầy đủ `Group Settings` & Danh sách ẩn UI cũ** | Figma Desktop/Mobile cho thứ tự: `Connected channels → Edit Group → Group Privacy → Pause Group → Archive Group` mà **vẫn giữ lối vào các mục còn lại & `Frequency Cap`** (không xóa mục nào). Chốt danh sách field/nút NFT/Blockchain/Gift/Crowdfunding/`Promotion Codes` cần ẩn. | [Mở Group Settings](http://192.168.1.30:3000/en/community/184/settings) |
| **`[BA Chốt]` Bỏ mã 4 chữ số sang `Publish Check` 1 bấm** | `FEAT-003-01` ghi rõ đây **chưa phải quyết định tự động** *(không được suy ra từ yêu cầu ẩn Blockchain)* — xin BA xác nhận chính thức bỏ ô nhập mã 4 chữ số để dùng `Publish Check` 1 bấm *(kèm UI modal nếu giữ hoặc đổi)*. | [Mở Create Pass](http://192.168.1.30:3000/en/community/184/project/332/membership/create) |
| **`[BA Chốt]` Nhãn `Private Pass` & Quyền sửa Pass *chưa có người mua*** | ① Cách hiển thị trạng thái `Listed`/`Unlisted` & thao tác cho **`Private Pass`** (vì không hiện trên Store). ② Chốt ma trận sửa cho Pass **đã Publish nhưng chưa có người nhận/mua**: có cho sửa **màu thẻ, `Who can join`, tăng/giảm `Max Supply`** không *(không tự suy rộng)*. | [Mở Pass Detail](http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166) |
| **`[BA Bàn giao]` Danh sách key `i18n`, Text nguồn & Translation** | Kiên sẽ gửi kèm screenshot/Figma các text đang thiếu; xin BA chốt text nguồn & bản dịch các ngôn ngữ hỗ trợ cho: `Draft`/`Publish`, thiếu ảnh/giá, Stripe chưa sẵn sàng, khóa trường sửa / giải thích tạo Pass mới / giá mới chỉ áp người mua mới, xóa bị chặn, `List`/`Unlist`, `Private Pass`, `Advanced options`, dòng `sale quantity` cũ *(không tự đặt text hay tự dịch)*. | — |

### 4.2 Xin API / Contract (Tâm — BE) & Bàn giao Đầu nối (Hoàng — FE)

| Hạng mục cần API / Chốt | Chi tiết cần Backend (`Tâm`) trả về / `Hoàng` bàn giao cho Kiên | Mục trong `FEAT-003-01` |
| :--- | :--- | :--- |
| **Contract API List CO & Search/Filter Project *(không cắt 100, không join)*** | API List trả đủ **tất cả Pass của Group**, kể cả Pass cũ chưa gắn Project (**không dùng join Project** gây mất dữ liệu); thống nhất contract search / phân trang / filter dùng chung với `FEAT-002-01` và đảm bảo filter Project không bị cắt ở `100` Project. | `Backend 1` · `FE 3` |
| **`Default Project` ngầm phía Server *(FE không gửi `projectId` cũng tạo được)*** | Chốt contract tạo Pass: khi FE không truyền `projectId`, BE tự tìm hoặc tạo ngầm `Default Project` đúng Group trong transaction (không dựa `updatedAt` gần nhất, không trùng khi concurrent); Group nhiều Project thì Project picker là tùy chọn không bắt buộc. | `Backend 1` · `FE 1` |
| **Contract `Draft` / `Publish`, Mặc định & `Lỗi API theo từng trường`** | `Draft` chỉ bắt buộc Tên; `Publish` kiểm tra Tên, Ảnh bìa, Giá (Có phí) và **trả lỗi gắn với từng field** để FE báo đúng chỗ thiếu; chốt biểu diễn mặc định `Activation = Hôm nay`, `Time zone = Group`, `Expiration = No expiration`, `Max Supply = No limit` (không ghi đè khi sửa Pass cũ). | `Backend 2` · `FE 1, 2` |
| **`Stripe Readiness` cho `Draft`, `Free Pass`, `Publish Draft cũ` & `List`** | `Draft` và `Free Pass` không check Stripe; kiểm tra Stripe readiness khi `Publish` Paid Pass (gồm Draft cũ) và khi `List` lại Paid Pass (gồm trường hợp Stripe bị ngắt sau Publish), trả lỗi rõ để FE dẫn tới cài đặt thanh toán. | `Backend 2` · `FE 2` |
| **Contract `Sửa / Xóa` sau Publish, Lý do khóa & `sale quantity` cũ** | API trả trạng thái khóa trường (`Free↔Paid`, `1 lần↔Định kỳ`, `Activation`, `Expiration` khi đã có người giữ/đơn hàng; + ma trận chưa có người mua), lý do không thể xóa (chỉ xóa khi 0 recipient & 0 order, kiểm tra lại tại server lúc thao tác), giữ điều khoản cũ khi đổi giá Subscription, và trả `sale quantity` lịch sử để FE hiện 1 dòng. | `Backend 3, 4` · `FE 2, 3` |
| **Tự động `Listed` sau Publish & Đích `Share` bàn giao cho `Hoàng` (`FEAT-004`)** | API Publish tự đánh dấu `Listed` (chốt biểu diễn `Private Pass`); thống nhất với `Tâm` + `Hoàng` Pass ID / route đích dẫn sang tab **`Share`** của `FEAT-004` sau Publish, và contract callback/trạng thái để `FEAT-004` nhúng form sửa dùng chung vào `Pass Page > Settings`. | `Backend 2` · `FE 2` · `Bàn giao 4` |
| **Nhận bàn giao `Project filter` (`FEAT-002-01`) & Route `Connected channels` (`FEAT-001-01`)** | Nhận từ `Hoàng` component **Project filter** (từ `FEAT-002-01`) nếu đã triển khai để Kiên hoàn thiện; thống nhất section/route **`Connected channels`** dùng chung của `FEAT-001-01` (Home / Tạo Pass / DM trỏ về cùng 1 chỗ); phối hợp làm mới Guide (`FEAT-002`) sau Publish/Xóa. | `Phối hợp` · `FE 3, 4` · `Bàn giao 1, 4` |
