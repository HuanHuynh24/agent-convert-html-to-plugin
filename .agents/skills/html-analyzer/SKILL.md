---
name: html-analyzer
description: Phân tích cấu trúc HTML để xác định các thành phần, layout, attributes và nội dung nhằm chuẩn bị cho việc chuyển đổi sang Gutenberg Blocks.
---

# Skill: HTML Analyzer

## Mục tiêu

Phân tích toàn diện một đoạn mã HTML để:
1. Nhận diện cấu trúc layout (section, container, grid, flex)
2. Xác định các thành phần UI (hero, card, button, image, text...)
3. Trích xuất các attributes cần thiết (class, id, src, href, alt, style...)
4. Phân loại nội dung: static (cố định) vs dynamic (cần attribute block)
5. Xác định responsive breakpoints và media queries

---

## Cấu trúc thư mục đầu vào

Mỗi **trang** được lưu trong một thư mục riêng bên trong `docs/`. Mỗi thư mục chứa:

```
docs/
├── {tên-trang}/              # Mỗi thư mục = 1 trang
│   ├── index.html            # File HTML chính của trang (BẮT BUỘC)
│   └── *.md / *.txt / ...   # Tài liệu bổ sung (tuỳ chọn)
├── {tên-trang-2}/
│   ├── index.html
│   └── notes.md
└── PROJECT.md                # Tài liệu chung của dự án
```

**Quy ước đặt tên thư mục:**
- Dùng chữ thường, nối bằng dấu gạch ngang (`-`)
- Tên thư mục = slug của trang → dùng làm gợi ý tên block
- Ví dụ: `trang-chu/` → block slug: `trang-chu` hoặc các section con của nó

---

## Bước 0 — Khám phá thư mục (Discovery)

**Thực hiện TRƯỚC KHI phân tích HTML:**

1. Dùng `list_dir` để liệt kê toàn bộ thư mục con trong `docs/`
2. Với mỗi thư mục, xác định:
   - Tên thư mục → tên trang
   - Có file `index.html` không?
   - Có file tài liệu nào khác không? (`.md`, `.txt`, `.json`, ...)
3. Đọc các file tài liệu bổ sung (nếu có) để lấy thêm ngữ cảnh về trang đó
4. Hỏi người dùng muốn phân tích trang nào nếu có nhiều thư mục

**Output mẫu của Bước 0:**
```
📁 Danh sách trang trong docs/
├── trang-chu/
│   ├── ✅ index.html (87 KB)
│   └── 📄 notes.md — ghi chú thiết kế
├── san-pham/
│   ├── ✅ index.html (45 KB)
│   └── 📄 blocks.md — danh sách block cần tạo
└── lien-he/
    └── ✅ index.html (12 KB)

→ Sẽ phân tích trang: [tên trang được chọn]
→ Đọc file bổ sung: [danh sách file .md nếu có]
```

---

## Bước 1 — Đọc tài liệu bổ sung (nếu có)

Trước khi đọc HTML, đọc các file `.md` / `.txt` trong thư mục trang đó để:
- Biết danh sách block cần tạo (nếu đã được liệt kê trước)
- Hiểu ngữ cảnh thiết kế (màu sắc, layout đặc biệt, ghi chú)
- Lấy tên block slug đã được đặt trước (nếu có)

---

## Bước 2 — Đọc và phân tích cấu trúc HTML tổng thể

- Đọc toàn bộ `index.html`
- Xác định thẻ `<body>` và các `<section>` / `<div>` con trực tiếp
- Mỗi **section lớn** = 1 **Gutenberg Block riêng biệt**
- Vẽ sơ đồ cây DOM tổng thể (tối đa 2 cấp — chỉ hiển thị cấp section)

**Output mẫu — Sơ đồ trang:**
```
📄 trang-chu/index.html
  ├── [1] section.hero-section          → Block: my-site/hero
  ├── [2] section.features-section      → Block: my-site/features
  ├── [3] div.products-grid             → Block: my-site/products-grid
  ├── [4] section.banner-cta            → Block: my-site/banner-cta
  └── [5] footer.site-footer            → Block: my-site/footer (nếu cần)
```

---

## Bước 3 — Phân tích chi tiết từng Block/Section

Với mỗi section đã xác định, thực hiện phân tích chi tiết:

### 3a — Vẽ sơ đồ cây DOM (tối đa 4 cấp)

```
div.hero-section
  └── div.hero-container
        ├── div.hero-content
        │     ├── h1.hero-title        [TEXT — dynamic]
        │     ├── p.hero-subtitle      [TEXT — dynamic]
        │     └── a.hero-cta           [LINK — dynamic]
        └── div.hero-image
              └── img.hero-img         [IMAGE — dynamic]
```

### 3b — Phân loại các phần tử

| Loại phần tử | Mô tả | Ví dụ |
|---|---|---|
| **TEXT** | Văn bản thuần/heading có thể thay đổi | `<h1>`, `<p>`, `<span>` |
| **RICH_TEXT** | Văn bản có thể chứa HTML | `<p>` với `<strong>`, `<a>` |
| **IMAGE** | Ảnh cần quản lý qua Media Library | `<img>`, `background-image` |
| **LINK** | URL + label có thể chỉnh sửa | `<a href>` |
| **STATIC** | Nội dung cố định, không cần attribute | icon decorative, divider |
| **REPEATER** | Danh sách lặp lại (list, grid of cards) | `<ul>`, danh sách sản phẩm |

### 3c — Trích xuất Attributes cần thiết

Với mỗi phần tử **dynamic**, xác định:

```yaml
- tên_attribute:
    type: string | url | boolean | number | array | object
    default: "Giá trị mặc định"
    source: "Tên phần tử HTML tương ứng"
    edit_component: TextControl | RichText | MediaUpload | URLInput | ToggleControl
```

**Ví dụ output:**
```yaml
attributes:
  - heading:
      type: string
      default: "Hero Heading"
      source: h1.hero-title
      edit_component: RichText

  - subheading:
      type: string
      default: "Subheading text"
      source: p.hero-subtitle
      edit_component: RichText

  - ctaLabel:
      type: string
      default: "Tìm hiểu thêm"
      source: a.hero-cta (text)
      edit_component: TextControl

  - ctaUrl:
      type: string
      default: "#"
      source: a.hero-cta (href)
      edit_component: URLInput

  - imageUrl:
      type: string
      default: ""
      source: img.hero-img (src)
      edit_component: MediaUpload

  - imageAlt:
      type: string
      default: ""
      source: img.hero-img (alt)
      edit_component: TextControl
```

### 3d — Phân tích CSS

- Xác định class CSS chính của block wrapper
- Liệt kê các class con quan trọng
- Nhận diện responsive styles (media queries)
- Ghi chú các CSS variables nếu có
- Xác định class naming: `wp-block-{namespace}-{slug}` sẽ thay thế class nào

**Output mẫu:**
```
Block wrapper class: .hero-section
  → Sẽ đổi thành: .wp-block-my-site-hero

Inner classes giữ nguyên:
  - .hero-container
  - .hero-content
  - .hero-title
  - .hero-cta

Responsive breakpoints:
  - max-width: 768px — stacked layout
  - max-width: 480px — full-width image
```

---

## Bước 4 — Tổng hợp báo cáo phân tích

Tạo báo cáo theo format sau:

```markdown
## Báo cáo phân tích trang: [tên-thư-mục]

### Thông tin chung
- Đường dẫn: docs/[tên-thư-mục]/index.html
- File bổ sung: [danh sách .md nếu có]
- Tổng số block xác định: N

### Danh sách Blocks
| # | Block slug | Loại | Số attributes |
|---|---|---|---|
| 1 | my-site/hero | Simple | 6 |
| 2 | my-site/features | Repeater | 3 + items[] |

---

### Block 1: my-site/hero
#### Cấu trúc DOM
[Sơ đồ cây]

#### Danh sách Attributes
[Bảng attributes]

#### CSS Classes cần giữ lại
[Danh sách]

#### Ghi chú đặc biệt
[Các điểm cần lưu ý khi convert]

---

### Block 2: my-site/features
[Tương tự...]
```

---

## Quy tắc quan trọng

1. **Discovery trước** — Luôn chạy Bước 0 trước khi đọc bất kỳ file HTML nào
2. **Đọc file .md bổ sung** — File tài liệu trong thư mục trang chứa ngữ cảnh quan trọng
3. **Mỗi section = 1 block** — Không gộp nhiều section vào 1 block
4. **Không giả định** — Chỉ phân tích những gì thực sự có trong HTML
5. **Ưu tiên tái sử dụng CSS** — Giữ lại classes gốc khi có thể
6. **Dynamic vs Static** — Chỉ tạo attribute cho những gì thực sự cần chỉnh sửa
7. **Repeater detection** — Nếu có danh sách lặp (>2 phần tử giống nhau), ghi chú là REPEATER
8. **Image background** — Nếu `background-image` trong inline style, tạo attribute `imageUrl`

---

## Ví dụ sử dụng

Khi nhận được yêu cầu phân tích HTML:

1. Chạy bước 1–5 theo thứ tự
2. Xuất báo cáo đầy đủ
3. Chuyển báo cáo này cho skill `gutenberg-block-builder` để tiến hành tạo block
