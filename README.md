| Property | Value |
| --- | --- |
| Mã & Tên Tính năng | FEAT-003 — Quản lý `Passes` cấp Group, Tạo & Sửa Pass 1 Màn hình, `Default Project` & Sắp xếp `Group Settings` |
| Trạng thái Spec gốc | DRAFTING (`30/11/2026` — `2026-11-30T09:43:35.219Z`) |
| Nhánh Dev & Tiến độ | `feat/feat-003` *(dựa trên `origin/main` `ddee1e340` — 18 file đã sửa, chưa commit)* |
| Độ ưu tiên | P1 - Cao |
| Cập nhật Báo cáo | `2026-12-01` |

# [FEAT-003] — BÁO CÁO TIẾN TRÌNH & ĐỐI CHIẾU NGHIỆM THU (`CO` RELEASE 1)

---

## MỤC 0: TÓM TẮT NGHIỆP VỤ, TRẠNG THÁI TRIỂN KHAI & CÂU HỎI MỞ

### 0.1 Tóm tắt Nghiệp vụ & Bảng Tiến độ Nhanh

- **Mục tiêu:** Rút gọn trải nghiệm khởi tạo và vận hành **Passes** cho **Community Owner (`CO`)**: gom toàn bộ Pass của Group vào 1 danh sách phẳng, đơn giản hóa quy trình Tạo/Sửa Pass (di chuyển Preview sang cột phải, `Max Supply` mặc định `No Limit`, `Who can join`, `Default Project`, bỏ mã 4 chữ số, validate thiếu ảnh bìa, fix modal Crop `1280×800`, ép giá `¥` JPY số nguyên, chặn Xóa Pass đã phát hành, chặn Publish Paid Pass thiếu Stripe, ẩn sạch UI NFT/Blockchain/Gift/Crowdfunding/Promotion Codes), và đưa `Connected channels` (LINE, Email) lên vị trí **#1** trong `Group Settings`.

| Khối chức năng | Trạng thái tổng | Chi tiết nhanh |
| :--- | :---: | :--- |
| **1. `Group Settings` đưa `Connected channels` lên #1** | ✅ **Đã xong phần sắp xếp** | Đã đổi tab mặc định & thứ tự sidebar (`settings/index.tsx`); kiểm tra label `未設定` & mô tả LINE |
| **2. Màn Tạo / Sửa Pass — Logic, Validate, Preview phải & Crop `1280×800`** | ✅ **Đã xong phần không đụng layout gộp** | Preview qua phải, Crop `1280×800`, `Max Supply = No Limit`, `Who can join`, `¥` integer, check Stripe, banner LINE, validate Cover + scroll, bỏ mã 4 số (`Q-02`), ẩn `Create Custom Project` (`Q-06`), bỏ modal *Pass or Gift* |
| **3. Màn Tạo / Sửa Pass — Gộp Step 2 vào 1 màn hình duy nhất** | 🔲 **Chưa làm (đụng UI mới / `Q-04`)** | Còn tách Step 1 & Step 2 (`Next`); chưa chuyển bộ chọn màu sang dưới Preview & chưa gom `Tùy chọn nâng cao` |
| **4. Ẩn UI NFT / Blockchain / Gift / Crowdfunding / Promotion Codes** | ✅ **Đã xong (nhiều màn hình)** | Đã ẩn ở List, Filter, Create, Detail, Info *(giữ nguyên DB & luồng `CL`)* |
| **5. Bảo vệ Xóa & Sửa Pass (`BR-06`, `Q-03`)** | ✅ **Đã xong UI Delete (`issued > 0`)** | Đã chặn nút Xóa trên Detail & Bulk List khi `issued > 0`; còn chờ BE chặn Server & khóa sửa giá sau giao dịch |
| **6. Danh sách `Passes` cấp Group & tách `Store > Listed Passes`** | 🔲 **Chưa làm (chờ `FEAT-001` / UI mới)** | Chưa làm trang Passes cấp Group phẳng, filter Project (`>= 2` Projects), nhãn trạng thái `Draft`/`Listed`/`Unlisted`, Empty State 4 yếu tố & redirect sang `Pass Page > Share` (`FEAT-004`) |

### 0.2 Trạng thái Quyết định (`DEC`) & Câu hỏi Mở (`Q`)

#### Các Quyết định Đã chốt (`RESOLVED`)

- `DEC-01` **— 1 danh sách `Passes` phẳng & quy tắc hiển thị `Project`:** 🔲 *Chờ làm cùng UI Group-level (`FEAT-001`).* *(Riêng phần ẩn `ProjectPicker` khi `<= 1` Project ở Tạo Pass đã xong.)*
- `DEC-02` **— Phân tách `Passes` vs `Store > Listed Passes` & chuẩn trạng thái `Draft` / `Listed` / `Unlisted`:** 🔲 *Chờ làm cùng trang Passes cấp Group (`FEAT-001` / `FEAT-006`).* *(Đã ẩn tab `Gift` & `Crowdfunding` của CO ở Project Passes.)*
- `DEC-03` **— Cơ chế `Default Project` khi tạo Pass:** ✅ *Đã làm trong `ProjectPicker.tsx` (ưu tiên `isDefault`, ẩn picker khi `<= 1` Project).*
- `DEC-04` **— Giữ `Max Supply` mặc định `No Limit` & chỉ ẩn giao diện NFT / Blockchain / Gift / Crowdfunding:** ✅ *Đã làm toàn bộ trên List / Filter / Create / Detail / Edit.*
- `DEC-05` **— Sắp xếp lại `Group Settings` đưa `Connected channels` lên #1:** ✅ *Đã làm tại `settings/index.tsx`.*
- `DEC-06` **— Đơn vị tiền tệ cố định `¥` (JPY) số nguyên:** ✅ *Đã làm tại `create/index.tsx` & `edit/index.tsx`.*
- `DEC-07` **— Nhãn `Who can join` giữ nguyên logic 4 loại quyền:** ✅ *Đã đổi nhãn tại Tạo / Đổi quyền / Chi tiết Pass, không đụng `Product Items`.*

#### Câu hỏi Mở (`OPEN`)

- `Q-01` *(Yama)* — Duyệt bảng chi tiết các trường NFT/Blockchain/Gift/Crowdfunding ẩn *(gồm `Promotion Codes`)*. **Trạng thái Code:** Đã ẩn sẵn theo đề xuất.
- `Q-02` *(Yama & Product Lead)* — Xác nhận chính thức bỏ mã xác nhận 4 chữ số (`Saving as Final`) khi Publish. **Trạng thái Code:** Đã thay bằng `ModalConfirm` 1 bấm ở Create / Detail / Edit / List *(giữ 4 số cho Delete)*.
- `Q-03` *(Yama)* — Trạng thái mặc định sau Publish (`Listed` vs `Unlisted`) & danh sách trường khóa sau giao dịch. **Trạng thái Code:** 🔲 Chờ chốt.
- `Q-04` *(Yama)* — Giữ `Subscription` (Tháng/Năm), bỏ `Listing Quantity` trùng `Max Supply`, gom trường phụ vào `Tùy chọn nâng cao` khi gộp 1 màn hình. **Trạng thái Code:** 🔲 Chờ chốt.
- `Q-05` *(Yama)* — Tạm giữ `Edit Group`, `Group Privacy`, `Archive Group`, `Pause Group`, `Frequency Cap` ở mục 5 `Group Settings`. **Trạng thái Code:** ✅ Đang giữ ở mục 5.
- `Q-06` *(Dev FE/BE)* — BE trả cờ `isDefault` cho Group `>= 2` Projects + ẩn nút `Create Custom Project`. **Trạng thái Code:** FE đã ẩn `Create Custom Project` & ưu tiên `isDefault`; ⏳ chờ BE chuẩn hóa cờ `isDefault`.
- `Q-07` *(Dev BE)* — Check tài khoản thanh toán (`Stripe`) khi Publish Paid Pass, gỡ khóa `Max Supply` cho `onChainId` cũ, chặn Delete/Edit ở Server, và rà bảng gắn `Project` cho Milestone 2. **Trạng thái Code:** FE đã chặn Publish Paid Pass thiếu Stripe & chặn Delete khi `issued > 0`; ⏳ chờ BE đồng bộ Server.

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

### 2.1 Trang `Group Settings` — Đưa `Connected channels` lên vị trí #1 (`DEC-05`, `AC-05`)

- **URL trang đích:**
  - Route: `/en/community/{communityId}/settings` *(mặc định mở `tab=channelConnection`)*
  - Localhost test (`Group 184`): http://localhost:3000/en/community/184/settings
  - Staging (`Group 184`): https://test-membership.scalably.com/en/community/184/settings
- **File sửa:** `settings/index.tsx`
- **Thay đổi:** Đổi tab mặc định & fallback từ `alias` sang `channelConnection`; sắp xếp sidebar đúng thứ tự: `1. Channel Connection` → `2. Login/Register Requirement` → `3. Group Alias` → `4. Analytics & Tracking` → `5. Frequency Cap (Weekly Limit)`.
- **Trạng thái:** ✅ Đã xong.

| Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :---: | :---: |
| ![Before Group Settings](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-1-settings.png) | ![After Group Settings](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-1-settings.png) |

---

### 2.2 Danh sách `Passes` — Ẩn `Gift` / `Crowdfunding` / `On Blockchain` & Khóa Xóa hàng loạt (`DEC-04`, `BR-04`, `BR-06`)

- **URL trang đích:**
  - Route danh sách Passes trong Project: `/en/community/{communityId}/project/{projectId}?kind=membership`
    - Localhost test (`Group 184 / Project 332`): http://localhost:3000/en/community/184/project/332?kind=membership
    - Staging (`Group 184 / Project 332`): https://test-membership.scalably.com/en/community/184/project/332?kind=membership
  - Route danh sách Project (nơi bấm tạo Pass bỏ chọn *Pass or Gift*): `/en/community/{communityId}/project`
    - Localhost test: http://localhost:3000/en/community/184/project · Staging: https://test-membership.scalably.com/en/community/184/project
- **File sửa:** `project/index.tsx`, `Project-Item-Card/index.tsx`, `Project-Filter-Item/index.tsx`, `pages/.../project/index.tsx`
- **Thay đổi:**
  - Ẩn tab `Gift` & `Crowdfunding` của CO; ẩn badge `On Blockchain`, lọc & nút bulk `Publish on Blockchain`.
  - Bỏ modal trung gian chọn *Pass or Gift* khi bấm Tạo Pass.
  - Khóa Xóa hàng loạt khi có Pass đã phát hành (`issued > 0`) và thay xác nhận bulk Save as Final sang 1-click confirm (`ModalConfirm`).
- **Còn chưa làm (nhóm `B2`):** Gom danh sách Passes cấp Group phẳng (khi `>= 2` Projects hiện bộ lọc & nhãn Project chữ nhỏ), chuẩn hóa bộ lọc `Draft` / `Listed` / `Unlisted`, Empty State 4 yếu tố (`FEAT-001`), tách `Store > Listed Passes`.

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Tab & Card Passes List** | ![Before Passes List](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-2-passes-list.png) | ![After Passes List](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-2-passes-list.png) |
| **Chặn Xóa hàng loạt Pass đã phát hành (`Issued: 5`)** | ![Before List Bulk Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-4-list-delete-guard.png) | ![After List Bulk Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-4-list-delete-guard.png) |

---

### 2.3 Màn hình `Create / Edit Pass` — Preview phải, `Max Supply = No Limit`, `Who can join`, Validate Cover, Crop `1280×800`, `ProjectPicker`, LINE & Giá JPY

- **URL trang đích:**
  - Create Pass theo Project: `/en/community/{communityId}/project/{projectId}/membership/create`
    - Localhost test: http://localhost:3000/en/community/184/project/332/membership/create
    - Staging: https://test-membership.scalably.com/en/community/184/project/332/membership/create
  - Create Pass cấp Group (`ProjectPicker`): `/en/community/{communityId}/membership/create`
    - Group `184` (có ≥ 2 Projects): http://localhost:3000/en/community/184/membership/create · https://test-membership.scalably.com/en/community/184/membership/create
    - Group `231` (chưa nối LINE, hiện banner nhắc): http://localhost:3000/en/community/231/membership/create · https://test-membership.scalably.com/en/community/231/membership/create
  - Edit Pass (cùng áp dụng Preview phải, giá `¥` số nguyên, `ModalConfirm` 1 bấm): `/en/community/{communityId}/project/{projectId}/membership/edit/{templateId}`
    - Localhost test (`Pass 1166`): http://localhost:3000/en/community/184/project/332/membership/edit/1166 · Staging: https://test-membership.scalably.com/en/community/184/project/332/membership/edit/1166
  - Link đích cài kênh LINE / Stripe từ Create Pass: `/en/community/{communityId}/settings?tab=channelConnection` và `/setting?settingTab=sellerSettings`
- **File sửa:** `create/index.tsx`, `edit/index.tsx`, `ProjectPicker.tsx`, `validation.ts`, `MemberCardTypeRadio/index.tsx`, `useImageCropUploadQueue.tsx`, `en/common.json`, `ja/common.json`, `types.d.ts`

#### 2.3.1 Đổi vị trí `Pass Preview` sang cột phải & `Max Supply` mặc định `No Limit`

| Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :---: | :---: |
| ![Before Create Pass Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-3a-create-pass-top.png) | ![After Create Pass Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-3a-create-pass-top.png) |

#### 2.3.2 Đổi nhãn `Who can join`, mặc định Listing `No Limit` & bỏ chữ `"NFTs"`

| Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :---: | :---: |
| ![Before Create Pass Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-3b-create-pass-lower.png) | ![After Create Pass Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-3b-create-pass-lower.png) |

#### 2.3.3 Validate thiếu Ảnh bìa / trường bắt buộc & tự cuộn tới lỗi đầu tiên

| Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :---: | :---: |
| ![Before Validation](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-4-create-validation.png) | ![After Validation](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-4-create-validation.png) |

#### 2.3.4 Fix modal Crop ảnh — nút `Cancel` / `Save` nằm trọn trong màn hình `1280×800`

| Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :---: | :---: |
| ![Before Crop Modal](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-5-crop-modal.png) | ![After Crop Modal](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-5-crop-modal.png) |

#### 2.3.5 `ProjectPicker` (ẩn `+ Create Custom Project`, ưu tiên `isDefault`, ẩn khi `<= 1` Project) & Banner nhắc nối LINE (Group `231`) & Giá `¥` số nguyên

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Dropdown `ProjectPicker` (Group `184` ≥ 2 Projects)** | ![Before ProjectPicker](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-1-project-picker.png) | ![After ProjectPicker](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-1-project-picker.png) |
| **Banner nhắc chưa nối LINE (Group `231`)** | ![Before LINE Banner](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-1b-line-banner.png) | ![After LINE Banner](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-1b-line-banner.png) |
| **Input giá `¥` JPY số nguyên (`Paid Access`)** | ![Before Paid Price](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-2-paid-price.png) | ![After Paid Price](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-2-paid-price.png) |

- **Các phần bổ sung đã code nhưng chưa có ảnh riêng / còn chờ:**
  - ✅ **Chặn Publish Paid Pass thiếu Stripe** *(vẫn cho `Save Draft`)*: đã code trong `create/index.tsx` kèm link tới `/setting?settingTab=sellerSettings` *(chưa kích hoạt trên ảnh vì tài khoản test Community `184` đã cài Stripe sẵn)*.
  - ✅ **Bỏ mã xác nhận 4 chữ số (`Q-02`)**: đã thay bằng `ModalConfirm` 1 bấm ở Create / Detail / Edit / Bulk List.
  - 🔲 **Chưa làm (`B2`):** Gộp Step 2 chỉnh màu vào cột phải dưới `Pass Preview` thành 1 trang duy nhất, gom `Tùy chọn nâng cao` (`Q-04`), ẩn `Listing Quantity` trùng lặp (`Q-04`), gỡ khóa `Max Supply` theo `onChainId` cũ (`Q-07`).

---

### 2.4 Trang Chi tiết Pass (`Pass Detail`) — Ẩn UI NFT / Blockchain / Gift / Crowdfunding / Promotion Codes & Chặn Xóa Pass đã phát hành (`BR-04`, `BR-06`)

- **URL trang đích:**
  - Route: `/en/community/{communityId}/project/{projectId}/membership/detail/{templateId}`
  - Localhost test (`Group 184 / Project 332 / Pass 1166`, `Issued: 5`): http://localhost:3000/en/community/184/project/332/membership/detail/1166
  - Staging (`Group 184 / Project 332 / Pass 1166`): https://test-membership.scalably.com/en/community/184/project/332/membership/detail/1166
- **File sửa:** `detail/index.tsx`, `detail/info.tsx`, `detail/card.tsx`, `modal-change-type.tsx`

| Hạng mục | Trước (`origin/main`) | Sau (`feat/feat-003`) |
| :--- | :---: | :---: |
| **Header & Cột phải (`Gift Now`, `Publish on Blockchain`, `Promotion Codes`, `Who can join`)** | ![Before Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6a-pass-detail-top.png) | ![After Pass Detail Top](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6a-pass-detail-top.png) |
| **`Listing Details` (`Gifted`, `Gift History`, `Crowdfunding Event`, `Blockchain Data`)** | ![Before Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-6b-pass-detail-lower.png) | ![After Pass Detail Lower](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-6b-pass-detail-lower.png) |
| **Chặn Xóa Pass khi đã phát hành (`Issued: 5`)** | ![Before Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/before-b1-3-detail-delete-guard.png) | ![After Detail Delete](https://raw.githubusercontent.com/kienScalaby/feat-003-report/main/screenshots/after-b1-3-detail-delete-guard.png) |

---

## PHẦN 3: KIẾN TRÚC, QUY TẮC NGHIỆP VỤ & TIÊU CHÍ NGHIỆM THU (`BR` & `AC`)

### 3.1 Ma trận Quy tắc Nghiệp vụ (`BR-01` → `BR-06`)

| Mã Rule | Nội dung theo Spec `30/11` | Trạng thái triển khai |
| :-: | :--- | :---: |
| **`BR-01`** | Group `0`/`1` Project ẩn bộ lọc & chữ Project; `>= 2` Projects chọn sẵn `Default Project` và ẩn `Create Custom Project` | 🟡 **Xong một nửa** *(xong `ProjectPicker` ở Create Pass; còn chờ danh sách Passes cấp Group)* |
| **`BR-02`** | Tách rõ `Passes` (tất cả trạng thái, nơi tạo duy nhất) vs `Store > Listed Passes` (chỉ `Listed`, không nút tạo) | 🔲 **Chưa làm** *(chờ UI/route `FEAT-001` & `FEAT-006`)* |
| **`BR-03`** | Validate Cover & field thiếu + scroll; Paid Pass `¥` integer & chặn Publish thiếu Stripe (cho Draft); Crop `Save` trong `1280×800`; gộp 1 màn hình & redirect sang `Share` | 🟡 **Xong 80%** *(xong toàn bộ validate, `¥`, Stripe, Crop `1280×800`, Preview phải; còn gộp Step 2 & redirect sang `FEAT-004`)* |
| **`BR-04`** | Ẩn hoàn toàn UI NFT/WAX/Blockchain/Gift/Crowdfunding mà không xóa dữ liệu DB | ✅ **Đã xong** |
| **`BR-05`** | `Group Settings` mở mặc định `#1 Connected channels` đúng thứ tự 5 nhóm; Tạo Pass có lối dẫn tới đây | ✅ **Đã xong phần Settings & Tạo Pass** *(còn trỏ đồng bộ từ Home `FEAT-002`)* |
| **`BR-06`** | Cho Xóa nếu `Draft` hoặc `0` holder/`0` order; khóa Xóa & chặn ở Server nếu đã có người giữ/đơn hàng | 🟡 **Xong tầng UI theo `issued > 0`** *(chờ thêm check `ordersCount` & validate phía BE `Q-07`)* |

### 3.2 Kết quả Kiểm tra Kỹ thuật & Checklist Dev

- **Kiểm tra sau lần sửa code cuối trên `feat/feat-003`:**
  - [x] `npx tsc --noEmit`: **0 lỗi**
  - [x] `npx eslint` trên 5 file TSX sửa cuối & 15 file TS/TSX Nhóm A trước đó: **0 errors** *(chỉ còn warnings `react-hooks/exhaustive-deps` có sẵn từ trước)*
  - [x] `node tests/unit/sso-verify-later.test.cjs`: **11/11 pass**
  - [x] Đối chiếu trực tiếp trên `http://localhost:3000` ở viewport `1280×800`: **13 cặp ảnh Before/After** *(riêng case thiếu Stripe chưa kích hoạt trực tiếp vì Community `184` đã cài Stripe sẵn)*
- **Hạng mục ngoài phạm vi `FEAT-003`:**
  - Chuyển đổi `Project` gắn với Pass/Item *(Milestone 2 — tách ticket riêng, không chặn Release 1)*.
  - `Pass Page > Share`, `Tracking Links`, `Members` (`FEAT-004`), Member Join / Mobile `My Passes` (`FEAT-005`), `Store > Offer ID` (`FEAT-006`).
