---
description: Chuyển đổi HTML thiết kế thành Gutenberg Block WordPress hoàn chỉnh (2-phase pipeline)
---

# Workflow: HTML → Gutenberg Block

Workflow này kết nối 2 skill thành pipeline:

```
docs/{tên-trang}/index.html
        │
        ▼
[Skill 1] html-analyzer
        │  Output: Báo cáo phân tích (DOM, attributes, CSS)
        │
        ▼
[Skill 2] gutenberg-block-builder
        │  Output: 5 files hoàn chỉnh
        ▼
src/blocks/{block-slug}/
    ├── block.json
    ├── index.js
    ├── edit.jsx
    ├── render.php
    └── style.css
```

---

## Thông tin cần có trước khi bắt đầu

Xác nhận với người dùng (nếu chưa rõ):
- **Plugin prefix**: tên prefix của plugin (ví dụ: `my-site`, `webtop`)
- **Trang cần xử lý**: tên thư mục trong `docs/` (ví dụ: `trang-chu`)
- **Block cần tạo**: tên block slug cụ thể, hoặc "tất cả" để tạo toàn bộ

---

## Phase 1 — Phân tích HTML (Skill: html-analyzer)

### Bước 1 — Discovery thư mục

// turbo
1. Chạy `list_dir` trên thư mục `docs/` để liệt kê tất cả trang

**Output mong đợi:**
```
📁 docs/
├── trang-chu/   ← index.html (87KB) + file .md (nếu có)
└── PROJECT.md
```

### Bước 2 — Đọc tài liệu bổ sung

// turbo
2. Với mỗi thư mục trang được chọn, đọc tất cả file `.md` bên trong (nếu có) để lấy ngữ cảnh

### Bước 3 — Phân tích HTML tổng thể

// turbo
3. Đọc `docs/{tên-trang}/index.html` và lập sơ đồ tổng thể:
   - Xác định thẻ `<body>` → các `<section>` / `<div>` con lớn
   - Mỗi section = 1 Gutenberg Block riêng
   - Output: bảng liệt kê tất cả blocks sẽ tạo

### Bước 4 — Phân tích chi tiết từng Block

// turbo
4. Với từng block được xác định, thực hiện:
   - Vẽ sơ đồ DOM (4 cấp)
   - Phân loại phần tử: TEXT / RICH_TEXT / IMAGE / LINK / STATIC / REPEATER
   - Trích xuất attributes + edit_component tương ứng
   - Liệt kê CSS classes cần giữ lại

### Bước 5 — Xuất báo cáo phân tích

// turbo
5. Tổng hợp và lưu báo cáo vào artifact file:  
   `C:\Users\ASUS\.gemini\antigravity\brain\{conversation-id}\phan-tich-{tên-trang}.md`

   Báo cáo gồm:
   - Bảng tổng hợp blocks (slug, loại, số attributes)
   - Chi tiết từng block: DOM + attributes + CSS + ghi chú

> ✅ **Kết thúc Phase 1** — Báo cáo phân tích là INPUT cho Phase 2

---

## Phase 2 — Tạo Block Files (Skill: gutenberg-block-builder)

Thực hiện lần lượt từng block trong báo cáo Phase 1.

### Bước 6 — Tạo `block.json`

// turbo
6. Ánh xạ attributes từ báo cáo sang JSON:
   - `apiVersion: 3` (bắt buộc)
   - `"render": "file:./render.php"` (bắt buộc)
   - `category: "{prefix}-blocks"` (khớp với plugin.php)
   - Mỗi attribute đúng type: `string` / `array` / `boolean`

   **Lưu tại:** `src/blocks/{block-slug}/block.json`

### Bước 7 — Tạo `index.js`

// turbo
7. Tạo file đăng ký block chuẩn:
   - `save: () => null` (server-side render)
   
   **Lưu tại:** `src/blocks/{block-slug}/index.js`

### Bước 8 — Tạo `edit.jsx`

// turbo
8. Tạo giao diện editor:
   - `useBlockProps()` trên wrapper
   - `InspectorControls` chia panel theo nhóm: Nội dung / CTA / Hình ảnh / ...
   - Ánh xạ edit_component: TextControl / RichText / MediaUpload / URLInput
   - Preview HTML giữ nguyên CSS classes từ HTML gốc

   **Lưu tại:** `src/blocks/{block-slug}/edit.jsx`

### Bước 9 — Tạo `render.php`

// turbo
9. Chuyển HTML gốc sang PHP template:
   - `get_block_wrapper_attributes()` trên wrapper
   - Escape tất cả output: `esc_html()` / `esc_url()` / `wp_kses_post()`
   - Fallback `?? ''` cho mọi attribute
   - REPEATER: dùng `foreach`

   **Lưu tại:** `src/blocks/{block-slug}/render.php`

### Bước 10 — Tạo `style.css`

// turbo
10. Scope tất cả CSS vào wrapper class:
    - Class wrapper: `.wp-block-{namespace}-{block-slug}`
    - Copy CSS gốc từ `<style>` trong HTML → scope vào wrapper
    - Thêm responsive breakpoints: 768px, 480px
    - **KHÔNG** dùng bare selectors (`h1 {}`, `p {}`, `a {}`)

    **Lưu tại:** `src/blocks/{block-slug}/style.css`

> ✅ **Kết thúc Phase 2** — Block sẵn sàng build với `@wordpress/scripts`

---

## Kết quả cuối cùng

Sau khi hoàn thành workflow, cấu trúc output là:

```
src/
└── blocks/
    ├── hero/
    │   ├── block.json
    │   ├── index.js
    │   ├── edit.jsx
    │   ├── render.php
    │   └── style.css
    ├── navbar/
    │   └── ... (5 files)
    └── {block-slug}/
        └── ... (5 files)
```

---

## Lệnh build sau khi hoàn thành

```bash
npm run build
```

Kết quả build được xuất ra `build/blocks/` và tự động đăng ký qua `plugin.php`.

---

## Ghi chú

- Mỗi lần thêm trang mới: tạo thư mục `docs/{tên-trang}/` với `index.html` bên trong
- Chạy lại workflow từ **Phase 1** để phân tích trang mới
- Nếu trang đã được phân tích (có file báo cáo): bỏ qua Phase 1, chạy thẳng Phase 2
