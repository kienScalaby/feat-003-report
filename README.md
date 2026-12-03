| Property | Value |
| --- | --- |
| Mã & Tên Tính năng | FEAT-003 — Quản lý `Passes` cấp Group, Tạo & Sửa Pass 1 Màn hình, `Default Project` & Sắp xếp `Group Settings` |
| Trạng thái Spec gốc | **`APPROVED (02/12/2026)`** *(UTC `2026-12-02T05:52:25.893Z` — chốt 100% `DEC-01` → `DEC-10`)* |
| Nhánh Dev & Tiến độ | `feat/feat-003` *(dựa trên `origin/main` `ddee1e340` — 18 file đã sửa, chưa commit)* |
| Độ ưu tiên | P1 - Cao |
| Cập nhật Báo cáo | `2026-12-03` |

# [FEAT-003] — BÁO CÁO TIẾN TRÌNH & ĐỐI CHIẾU NGHIỆM THU (`CO` RELEASE 1)

---

## MỤC 0: TÓM TẮT NGHIỆP VỤ, TRẠNG THÁI TRIỂN KHAI & CÂU HỎI MỞ

### 0.1 Tóm tắt Nghiệp vụ & Bảng Tiến độ Nhanh

- **Mục tiêu:** Rút gọn trải nghiệm khởi tạo và vận hành **Passes** cho **Community Owner (`CO`)**: gom toàn bộ Pass của Group vào 1 danh sách phẳng, gộp Tạo/Sửa Pass thành 1 màn hình duy nhất (5 trường cốt lõi ở mặt trước + khối thu gọn `Advanced options`, Preview bên phải kèm chỉnh màu, `Max Supply` mặc định `No Limit`, `Who can join`, `Default Project` lấy Project tạo đầu tiên, bỏ mã 4 chữ số, tự động `Listed` sau Publish, validate thiếu ảnh bìa, fix modal Crop `1280×800`, ép giá `¥` JPY số nguyên, bảo vệ Sửa/Xóa Pass đã xuất bản, chỉ kiểm tra Stripe khi Publish/List Paid Pass, ẩn sạch UI NFT/Blockchain/Gift/Crowdfunding/`Promotion Codes`), và sắp xếp `Group Settings` đưa `Connected channels` (LINE, Email) lên vị trí **#1** và đẩy `Pause`/`Archive Group` xuống cuối.

| Khối chức năng | Trạng thái tổng | Chi tiết nhanh |
| :--- | :---: | :--- |
| **1. `Group Settings` đưa `Connected channels` lên #1** | 🟡 **Đã xong phần đầu (`#1`–`#4` + `Frequency Cap`)** | Đã đổi tab mặc định & thứ tự 5 tab đầu (`settings/index.tsx`); còn ghép đủ `#5 Edit Group` → `#6 Group Privacy` → `#7 Pause Group` → `#8 Archive Group` (`DEC-09`, phối hợp `FEAT-001-01`) |
| **2. Màn Tạo / Sửa Pass — Logic, Validate, Preview phải & Crop `1280×800`** | ✅ **Đã xong phần không đụng layout gộp** | Preview qua phải, Crop `1280×800`, `Max Supply = No Limit`, `Who can join`, `¥` integer (`DEC-10`), check Stripe Paid Pass, banner LINE, validate Cover + scroll, bỏ mã 4 số (`DEC-04`), ẩn `Create Custom Project` (`DEC-03`), bỏ modal *Pass or Gift*. Còn hiển thị 1 dòng `Listing Quantity` cũ trên Detail (`DEC-05`) |
| **3. Màn Tạo / Sửa Pass — Gộp Step 2 & `Advanced options` vào 1 màn hình** | 🔲 **Chưa làm (`DEC-04` mới chốt `02/12`)** | Mặt trước chỉ giữ **5 trường cốt lõi** (+ `Project`), chuyển bộ chọn màu xuống ngay dưới Preview, gom trường phụ vào khối thu gọn `Advanced options` (đóng mặc định), bỏ `Listing Quantity` trên Pass mới |
| **4. Ẩn UI NFT / Blockchain / Gift / Crowdfunding / `Promotion Codes`** | ✅ **Đã xong (nhiều màn hình)** | Đã chốt chính thức tại `DEC-08` (ẩn ở List, Filter, Create, Detail, Info; giữ DB & để mã/Gift đang chạy chạy đến hết hạn) |
| **5. Bảo vệ Xóa & Sửa Pass (`DEC-06`, `BR-04`)** | 🟡 **Đã xong UI Delete (`issued > 0`)** | Đã chặn nút Xóa trên Detail & Bulk List khi `issued > 0`; còn check thêm `ordersCount`, chặn Server, khóa đổi `Free↔Paid`/`1 lần↔Định kỳ`/`Activation`/`Expiration` & cho sửa Giá/Chu kỳ cho người mua mới kèm chú thích |
| **6. Danh sách `Passes` cấp Group, tự động `Listed` & `Store > Listed Passes`** | 🔲 **Chưa làm (chờ `FEAT-001` / `FEAT-004`)** | Chưa làm trang Passes cấp Group phẳng, filter Project (`>= 2` Projects, `Default Project` = Project tạo đầu tiên), tự động `Listed` sau Publish (`DEC-02`, trừ `Private Pass`), Empty State 4 yếu tố & redirect sang `Pass Page > Share` (`FEAT-004`) |

### 0.2 Trạng thái Quyết định (`DEC-01` → `DEC-10`) & Các Task Liên quan (`02/12/2026`)

> Spec `FEAT-003` đã chuyển sang **`APPROVED (02/12/2026)`** — **đã chốt 100% (`Q-01` → `Q-07` thành `DEC-01` → `DEC-10`)**, không còn câu hỏi mở chặn triển khai.

#### Toàn bộ Quyết định Đã chốt (`DEC-01` → `DEC-10`)

- `DEC-01` **— 1 danh sách `Passes` phẳng & quy tắc hiển thị `Project`:** 🔲 *Chờ làm cùng UI Group-level (`FEAT-001`).* *(Đã ẩn `ProjectPicker` khi `<= 1` Project ở Tạo Pass.)*
- `DEC-02` **— Phân tách `Passes` vs `Store > Listed Passes` & tự động `Listed` sau Publish:** 🔲 *Chờ gắn danh sách cấp Group (`FEAT-001` / `FEAT-006`) và tự động `Listed` khi Publish (trừ `Private Pass` không hiện trên Store, chỉ nhận qua link).* *(Đã ẩn tab `Gift` & `Crowdfunding` của CO.)*
- `DEC-03` **— Cơ chế `Default Project` (lấy Project tạo đầu tiên / cũ nhất khi `>= 2` Projects):** 🟡 *FE đã ẩn `Create Custom Project` & ưu tiên `isDefault`; ⏳ chờ BE đồng bộ chọn Project tạo đầu tiên.*
- `DEC-04` **— Bố cục 1 màn hình (5 trường chính + `Advanced options`), Validate & Bỏ mã 4 số:** 🟡 *Đã xong Preview bên phải, Crop `1280×800`, `Who can join`, validate & bỏ mã 4 số (`Publish Check` 1 bấm); 🔲 còn gom trường phụ vào `Advanced options` & kéo chọn màu xuống dưới Preview + redirect `Share` (`FEAT-004`).*
- `DEC-05` **— `Max Supply` & tương thích `Listing Quantity` cũ:** 🟡 *Đã mặc định `Max Supply = No Limit`; 🔲 còn ẩn `Listing Quantity` ở Pass mới và hiển thị 1 dòng `Listing Quantity` cũ trên Chi tiết Pass.*
- `DEC-06` **— Quy tắc Sửa & Xóa Pass đã xuất bản:** 🟡 *Đã chặn UI Delete khi `issued > 0`; 🔲 còn check `ordersCount`, khóa đổi `Miễn phí ↔ Có phí`, `1 lần ↔ Định kỳ`, `Activation`, `Expiration`, cho sửa Giá/Chu kỳ cho người mua mới (đổi giá Subscription cũ tách sang task sau Release 1), và chờ BE chặn Server.*
- `DEC-07` **— Ma trận kiểm tra Stripe Connect:** 🟡 *FE đã chặn Publish Paid Pass thiếu Stripe & cho `Save Draft`; ⏳ chờ BE gỡ check Stripe khỏi `Draft`/`Free Pass` và đồng bộ check khi Publish Draft cũ / List Paid Pass.*
- `DEC-08` **— Ẩn UI NFT / Blockchain / Gift / Crowdfunding / `Promotion Codes` giữ DB:** ✅ *Đã ẩn toàn bộ trên List / Filter / Create / Detail / Edit (dữ liệu & mã/Gift đang chạy tiếp tục hoạt động đến hết hạn).*
- `DEC-09` **— Thứ tự mới `Group Settings`:** 🟡 *Đã đặt `1. Connected channels` lên đầu (mục `#1`–`#4` + `Frequency Cap`); 🔲 còn xếp đủ `#5 Edit Group` → `#6 Group Privacy` → `#7 Pause Group` → `#8 Archive Group` (`FEAT-001-01`).*
- `DEC-10` **— Đơn vị tiền tệ cố định `¥` (JPY) số nguyên:** ✅ *Đã làm tại `create/index.tsx` & `edit/index.tsx`.*

#### Tình trạng Các Task Liên quan trên `md.is.community` (`02/12/2026`)

| Task | Trạng thái | Cập nhật nổi bật (`02/12/2026`) |
| :--- | :---: | :--- |
| **`FEAT-001`** *(Left Menu CO, `View as Member` & 4 Luật)* | **`APPROVED`** | Updated `DEC-05`: `Introduction` **luôn hiển thị** phía Member (UI mặc định *"Nội dung đang được cập nhật"* khi chưa setup); chỉ ẩn `Store`, `Product List`, `Portal/Review` khi rỗng |
| **`FEAT-001-01`** *(API Contract, Left Menu & gộp `Group Settings`)* | `Đang mở` *(due `08/12`)* | Bổ sung phạm vi gộp `Edit Group`, `Group Privacy`, `Archive Group`, `Pause Group` vào `Group Settings` (`Tâm` BE, `Hoàng` FE, thống nhất route LINE/Email với `Kiên`) |
| **`FEAT-001-02`** *(Ẩn mục trống Member, Empty State CO & LINE Onboarding)* | `Đang mở` *(due `08/12`)* | Cập nhật `Introduction` mặc định + phạm vi LINE Onboarding (`Hoàng`); `Kiên` bàn giao route Tạo Pass (`001-03`) & làm dòng nhắc Home (`002-01`) |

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
    CheckValid -- "Đủ" --> Confirm1["✅ Publish Check 1 bấm (bỏ mã 4 số)"]
    Confirm1 --> Detail["✅ Pass Detail: Ẩn NFT/Gift/Crowdfunding/PromoCodes + Khóa Delete nếu issued > 0"]
    Detail -. "Chờ FEAT-004" .-> Share["🔲 Redirect thẳng sang Pass Page > Tab Share"]
    Settings["CO bấm Group Settings"] --> Channels["✅ Mở mặc định #1: Connected channels (LINE / Email)"]
```

---

## PHẦN 2: ĐỐI CHIẾU CHI TIẾT TỪNG MÀN HÌNH & ẢNH TRƯỚC / SAU (`1280×800`)

### 2.1 Trang `Group Settings` — Đưa `Connected channels` lên vị trí #1 (`DEC-09`, `BR-06`)

- **File sửa:** `settings/index.tsx`
- **Thay đổi:** Đổi tab mặc định & fallback từ `alias` sang `channelConnection`; sắp xếp sidebar hiện tại: `1. Channel Connection` → `2. Login/Register Requirement` → `3. Group Alias` → `4. Analytics & Tracking` → `5. Frequency Cap (Weekly Limit)`.
- **Trạng thái:** 🟡 Đã xong phần đầu `#1`–`#4` & `Frequency Cap` *(còn ghép `#5 Edit Group` → `#6 Group Privacy` → `#7 Pause Group` → `#8 Archive Group` theo `DEC-09` & `FEAT-001-01`)*.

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

- **Hạng mục còn lại sau bản `APPROVED (02/12)`:**
  - 🔲 **Gộp 1 màn hình (`DEC-04`, `DEC-05`):** Mặt trước chỉ giữ **5 trường cốt lõi** (+ `Project`), kéo bộ chọn màu xuống ngay dưới `Pass Preview`, gom trường phụ vào khối thu gọn **`Advanced options`** (đóng mặc định), bỏ `Listing Quantity` trên Pass mới & gỡ khóa `Max Supply` theo `onChainId` cũ.
  - 🔲 **Bảo vệ Sửa Pass đã có người giữ/đơn hàng (`DEC-06`) & Stripe Draft/Free (`DEC-07`):** Khóa đổi `Miễn phí ↔ Có phí`, `1 lần ↔ Định kỳ`, `Activation date`, `Expiration date`; cho sửa Giá/Chu kỳ cho người mua mới kèm ghi chú; chờ BE gỡ check Stripe cho `Draft`/`Free Pass`.
  - 🔲 **Hiển thị `Listing Quantity` cũ trên Chi tiết Pass (`DEC-05`):** Pass cũ có `Listing Quantity` riêng hiển thị thành 1 dòng thông tin rõ ràng.

---

### 2.4 Trang Chi tiết Pass (`Pass Detail`) — Ẩn UI NFT / Blockchain / Gift / Crowdfunding / Promotion Codes & Chặn Xóa Pass đã phát hành (`BR-04`, `BR-06`)

- **File sửa:** `detail/index.tsx`, `detail/info.tsx`, `detail/card.tsx`, `modal-change-type.tsx`

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Header & Cột phải (`Gift Now`, `Publish on Blockchain`, `Promotion Codes`, `Who can join`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6a-pass-detail-top.png) | ![After Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6a-pass-detail-top.png) |
| **`Listing Details` (`Gifted`, `Gift History`, `Crowdfunding Event`, `Blockchain Data`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6b-pass-detail-lower.png) | ![After Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6b-pass-detail-lower.png) |
| **Chặn Xóa Pass khi đã phát hành (`Issued: 5`)**<br>http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 | ![Before Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-3-detail-delete-guard.png) | ![After Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-3-detail-delete-guard.png) |

---

## PHẦN 3: KIẾN TRÚC, QUY TẮC NGHIỆP VỤ & TIÊU CHÍ NGHIỆM THU (`BR` & `AC`)

### 3.1 Ma trận Quy tắc Nghiệp vụ (`BR-01` → `BR-06` theo `APPROVED 02/12`)

| Mã Rule | Nội dung theo Spec `APPROVED 02/12` | Trạng thái triển khai |
| :-: | :--- | :---: |
| **`BR-01`** | Danh sách `Passes` cấp Group phẳng; `0`/`1` Project ẩn mọi chữ Project; `>= 2` Projects hiện lọc & chọn sẵn Project tạo đầu tiên (cũ nhất), ẩn `Create Custom Project` | 🟡 **Xong phần `ProjectPicker` (`create`)** *(chờ danh sách `Passes` cấp Group & BE trả Project tạo đầu tiên `DEC-03`)* |
| **`BR-02`** | `Draft` chỉ cần Tên (không check Stripe); `Free Pass` không check Stripe; `Paid Pass` chỉ check Stripe khi Publish/List; Crop `Save` gọn `1280×800`; bỏ mã 4 số (`Publish Check` 1 bấm) | 🟡 **Xong validate, `¥`, Crop, bỏ mã 4 số & check Stripe Publish Paid Pass** *(còn chờ BE gỡ check Stripe cho `Draft`/`Free Pass`, rà `Save Draft` & gộp `Advanced options`)* |
| **`BR-03`** | Publish xong tự động `Listed` (trừ `Private Pass` không hiện trên Store) và chuyển sang `Pass Page > Share`; Store stock = `Max Supply - issued` (Pass cũ giữ & hiện 1 dòng `Listing Quantity`) | 🔲 **Chưa làm** *(chờ khớp nối `FEAT-004`, tự động `Listed` & hiển thị 1 dòng `Listing Quantity` cũ)* |
| **`BR-04`** | `0` người nhận & `0` đơn hàng cho Xóa; `>= 1` người nhận/đơn hàng cấm Xóa (UI & Server), khóa `Free↔Paid`/`1 lần↔Định kỳ`/`Activation`/`Expiration`, cho sửa Giá/Chu kỳ cho người mua mới | 🟡 **Xong chặn Xóa UI (`issued > 0`)** *(còn check `ordersCount`, khóa trường sửa trên Edit & chặn phía BE)* |
| **`BR-05`** | Ẩn hoàn toàn UI NFT/WAX/Blockchain/Gift/Crowdfunding/`Promotion Codes` mà không xóa DB (mã/Gift đang chạy tiếp tục đến hết hạn) | ✅ **Đã xong** |
| **`BR-06`** | `Group Settings` mở mặc định `#1 Connected channels`, xếp đủ `#1` → `#8` với `Pause Group` & `Archive Group` ở cuối (tạm giữ `Frequency Cap` ở Release 1) | 🟡 **Xong `#1`–`#4` + `Frequency Cap`** *(còn ghép `#5 Edit Group` → `#8 Archive Group` theo `DEC-09` & `FEAT-001-01`)* |

### 3.2 Kết quả Kiểm tra Kỹ thuật & Checklist Dev

- **Kiểm tra sau lần sửa code cuối trên `feat/feat-003`:**
  - [x] `npx tsc --noEmit`: **0 lỗi**
  - [x] `npx eslint` trên 5 file TSX sửa cuối & 15 file TS/TSX Nhóm A trước đó: **0 errors** *(chỉ còn warnings `react-hooks/exhaustive-deps` có sẵn từ trước)*
  - [x] `node tests/unit/sso-verify-later.test.cjs`: **11/11 pass**
  - [x] Chụp ảnh đối chiếu Trước / Sau ở viewport `1280×800`: **13 cặp ảnh Before/After** *(riêng case thiếu Stripe chưa kích hoạt trực tiếp vì Community `184` đã cài Stripe sẵn)*
- **Hạng mục ngoài phạm vi `FEAT-003`:**
  - Chính sách đổi giá / xác nhận đồng ý gia hạn cho khách `Subscription` hiện hữu *(tách thành task riêng sau Release 1 — `DEC-06`)*.
  - `Pass Page > Share`, `Tracking Links`, `Members` (`FEAT-004`), Member Join / Mobile `My Passes` (`FEAT-005`), `Store > Offer ID` (`FEAT-006` Release 2), dời `Frequency Cap` sang `Direct Marketing` (Release 3).
  - Chuyển đổi `Project` gắn với Pass/Item *(đã xác nhận 4 bảng: `project_members`, `templates`, `product_offers`, `crowd_funding`)* & vị trí mới cho `Create Project` / `CL`.

---

## PHẦN 4: PHẦN NHẬP PHẢN HỒI CHO DESIGNER (XIN FIGMA) & BACKEND (XIN API / CHỐT NGHIỆP VỤ)

> Designer / BA / Backend có thể điền trực tiếp **Link Figma**, **API Endpoint / Payload**, tích xác nhận và ghi chú ngay tại bảng dưới đây, sau đó bấm nút **Copy kết quả** hoặc **Copy link kèm dữ liệu** để gửi lại cho Dev.

### 4.1 Phần dành cho Designer & BA — Xin Figma & Bộ Copy (`DEC-01`, `DEC-04`, `DEC-05`, `DEC-09`)

| Hạng mục cần Figma | Chi tiết cần Design thiết kế / BA chốt | Màn hình liên quan |
| :--- | :--- | :--- |
| **Trang `Group Settings` hợp nhất (`#1` → `#8`, Desktop & Mobile)** | Gộp thêm `#5 Edit Group`, `#6 Group Privacy`, `#7 Pause Group`, `#8 Archive Group` vào cùng trang `Group Settings` với `#1 Connected channels` (`FEAT-001-01`). Chốt layout dạng sidebar tab hay cuộn 1 trang dài. | http://192.168.1.30:3000/en/community/184/settings |
| **Tạo / Sửa Pass 1 trang (`Advanced options` + Chọn màu dưới Preview)** | Mẫu UI khối thu gọn `Advanced options` (7 trường đóng mặc định), bộ chọn màu nền/chữ đặt ngay dưới `Pass Preview` bên phải, layout Mobile, và dòng cảnh báo khóa trường / sửa giá khi Pass đã có người mua (`DEC-06`). | http://192.168.1.30:3000/en/community/184/project/332/membership/create |
| **Hộp thoại `Publish Check` 1 bấm & Banner LINE / Stripe** | UI chuẩn cho modal xác nhận `Publish Check` (thay mã 4 số ở Create / Edit / Bulk List), banner nhắc chưa nối LINE trên Tạo Pass, và thông báo chặn thiếu Stripe khi Publish/List Paid Pass (`DEC-04`, `DEC-07`). | http://192.168.1.30:3000/en/community/184/project/332/membership/create |
| **Danh sách `Passes` cấp Group phẳng & Empty State (`FEAT-001`)** | Bộ lọc `Project` ở đầu trang, vị trí & cỡ chữ tên `Project` nhỏ trên từng Card Pass (`>= 2` Projects), màn hình lọc 0 kết quả (`Xóa bộ lọc`), Empty State 4 yếu tố CO & `Introduction` mặc định Member (`FEAT-001-02`). | http://192.168.1.30:3000/en/community/184/project/332?kind=membership |
| **Hiển thị 1 dòng `Listing Quantity` cũ trên `Pass Detail`** | Nhãn chữ, vị trí hiển thị tại khối `Listing Details` và câu giải thích ngắn để CO phân biệt với `Max Supply` trên các Pass cũ (`DEC-05`). | http://192.168.1.30:3000/en/community/184/project/332/membership/detail/1166 |
| **Bộ Copy chuẩn (VI / EN / JA) từ BA** | Text chính thức cho: `Advanced options`, trạng thái `Draft` / `Listed` / `Unlisted`, tiêu đề & nút `Publish Check`, ghi chú *"Giá/chu kỳ mới chỉ áp dụng cho người mua mới"*, và câu báo lỗi thiếu Stripe. | — |

### 4.2 Phần dành cho Backend & Team — Xin API, Schema & Chốt Phối hợp (`DEC-02`, `DEC-03`, `DEC-06`, `DEC-07`)

| Hạng mục cần API / Chốt | Chi tiết cần Backend trả về / Team xác nhận | Tham chiếu Spec |
| :--- | :--- | :--- |
| **Sửa kiểm tra Stripe Connect theo ma trận `DEC-07`** | Gỡ check Stripe khỏi luồng lưu `Draft` (kể cả Có phí) & tạo/xuất bản `Free Pass`; bổ sung check Stripe khi `Publish` Draft cũ / batch publish & `List` lại Paid Pass + mã lỗi chuẩn để FE dẫn sang cài đặt Stripe. | `DEC-07`, `BR-02`, `AC-03` |
| **`Default Project` là Project tạo đầu tiên (cũ nhất)** | API danh sách `Project` trả cờ `isDefault` đúng vào Project tạo sớm nhất khi Group có `>= 2` Projects (hoặc xác nhận để FE tự sort theo `createdAt` / `id` tăng dần). | `DEC-03`, `BR-01`, `AC-01` |
| **Cờ / đếm `ordersCount` & Chặn Sửa/Xóa Pass ở Server** | API Pass trả `ordersCount` (hoặc cờ `canDelete`); làm rõ đơn `failed`/`cancelled`/`expired` có tính là đơn hàng cấm Xóa không; BE chặn Delete (`400`/`409`) & khóa đổi `Free↔Paid`, `1 lần↔Định kỳ`, `Activation`, `Expiration`. | `DEC-06`, `BR-04`, `AC-04` |
| **Tự động `Listed`, `Private Pass` & Đổi giá `Subscription`** | API Publish tự đánh dấu `Listed` (`onSale = true`); chốt nhãn hiển thị trong quản trị cho `Private Pass` đã xuất bản; xác nhận cơ chế BE/Stripe bảo toàn giá & chu kỳ cũ cho người đang giữ `Subscription` khi CO đổi giá. | `DEC-02`, `DEC-06`, `BR-03` |
| **Sửa `Listing Quantity` cũ & 2 đầu việc rà DB song song** | Chốt khi Edit Pass cũ có `Listing Quantity` riêng thì ẩn ô sửa (giữ nguyên DB) hay vẫn cho chỉnh; BE thống kê số Group Prod đang chạy `Promotion Codes`/`Gift`/`Crowdfunding` & xác nhận 4 bảng gắn `Project`. | `DEC-05`, `DEC-08` |
| **Phân công FE & Thống nhất Route (`Hoàng` ↔ `Kiên` ↔ `Tâm`)** | Chốt `Hoàng` hay `Kiên` code phần gộp `#5`–`#8` vào `Group Settings` (`FEAT-001-01` vs `DEC-09`); thống nhất query/route mở LINE/Email Settings (`?tab=channelConnection`), route Tạo Pass (`001-03`) & route `Pass Page > Share` (`FEAT-004`). | `DEC-09`, `FEAT-001-01`, `FEAT-004` |
