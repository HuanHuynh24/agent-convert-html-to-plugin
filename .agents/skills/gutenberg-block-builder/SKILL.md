---
name: gutenberg-block-builder
description: Tái tổ chức mã HTML đã được phân tích thành đầy đủ các file của một Gutenberg Block WordPress (block.json, index.js, edit.jsx, render.php, style.css). Hỗ trợ chỉnh sửa nội dung text, hình ảnh, và tuỳ chỉnh màu sắc trực tiếp trong Gutenberg Editor.
---

# Skill: Gutenberg Block Builder

## Mục tiêu

Dựa trên báo cáo phân tích từ skill `html-analyzer`, tạo ra bộ 5 file hoàn chỉnh cho một WordPress Gutenberg Block:

| File | Vai trò |
|---|---|
| `block.json` | Metadata, khai báo attributes |
| `index.js` | Đăng ký block với WordPress |
| `edit.jsx` | Giao diện chỉnh sửa trong editor (text + ảnh) |
| `render.php` | Server-side render khi hiển thị frontend |
| `style.css` | CSS scoped cho block |

---

## Tiền điều kiện

Trước khi chạy skill này, **bắt buộc** phải có:
- Báo cáo phân tích từ skill `html-analyzer` (hoặc tương đương)
- Tên plugin prefix (ví dụ: `my-site`)
- Tên block slug (ví dụ: `hero`, `banner`, `card-grid`)

---

## Quy trình tạo block (Từng bước)

---

### Bước 1 — Tạo `block.json`

Ánh xạ từng attribute trong báo cáo sang khai báo JSON:

```json
{
  "apiVersion": 3,
  "name": "{prefix}/{block-slug}",
  "title": "{Block Title}",
  "description": "{Mô tả ngắn gọn}",
  "category": "{prefix}-blocks",
  "icon": "cover-image",
  "editorScript": "file:./index.js",
  "style": "file:./style.css",
  "render": "file:./render.php",
  "supports": { "html": false },
  "attributes": {
    // Mỗi attribute từ báo cáo phân tích
  }
}
```

**Quy tắc ánh xạ attribute:**

| Loại từ html-analyzer | JSON type | Ví dụ |
|---|---|---|
| TEXT / RICH_TEXT | `"string"` | `{ "type": "string", "default": "..." }` |
| IMAGE (url) | `"string"` | `{ "type": "string", "default": "" }` |
| IMAGE (alt) | `"string"` | `{ "type": "string", "default": "" }` |
| IMAGE (id) | `"number"` | `{ "type": "number", "default": 0 }` |
| LINK (url) | `"string"` | `{ "type": "string", "default": "#" }` |
| LINK (label) | `"string"` | `{ "type": "string", "default": "..." }` |
| REPEATER | `"array"` | `{ "type": "array", "default": [] }` |
| Toggle/Visibility | `"boolean"` | `{ "type": "boolean", "default": true }` |

> **Lưu ý IMAGE:** Khi dùng MediaUpload, cần khai báo **cả 2** attribute: `imageUrl` (string) và `imageId` (number) để WordPress quản lý đúng media.

---

### Bước 2 — Tạo `index.js`

File này giữ nguyên pattern chuẩn, KHÔNG thay đổi:

```javascript
import { registerBlockType } from '@wordpress/blocks';
import metadata from './block.json';
import Edit from './edit';

registerBlockType( metadata.name, {
    edit: Edit,
    save: () => null, // Server-side render via render.php
} );
```

---

### Bước 3 — Tạo `edit.jsx` (Text + Image + Color editing)

Đây là file quan trọng nhất cho phép người dùng chỉnh sửa nội dung trực tiếp trong Gutenberg Editor.

#### 3a. Import đầy đủ các components

```jsx
import {
    useBlockProps,
    InspectorControls,
    RichText,              // ← Chỉnh sửa text có format (h1, p, bold, ...)
    MediaUpload,           // ← Chọn ảnh từ WordPress Media Library
    MediaUploadCheck,      // ← Wrapper kiểm tra quyền upload
    URLInput,              // ← Nhập URL có autocomplete
    PanelColorSettings,    // ← Bảng chọn màu tích hợp WP (text/background)
    withColors,            // ← HOC tự động sync color attributes
    getColorClassName,     // ← Tạo class CSS tương ứng màu WP palette
} from '@wordpress/block-editor';
import {
    PanelBody,
    TextControl,     // ← Input text đơn giản (không format)
    TextareaControl, // ← Textarea nhiều dòng
    Button,          // ← Nút bấm (dùng cho Remove Image)
    ToggleControl,   // ← On/Off toggle
    ColorPalette,    // ← Bộ chọn màu thủ công (hex/rgba)
} from '@wordpress/components';
import { __ } from '@wordpress/i18n';
```

---

#### 3b. Pattern chỉnh sửa TEXT

Có 2 cách chỉnh sửa text tùy vào loại nội dung:

**Cách 1: `RichText` — Click trực tiếp vào preview để chỉnh sửa**
> Dùng cho: Heading, paragraph, button label — nội dung nổi bật muốn inline edit

```jsx
// Trong phần preview:
<RichText
    tagName="h1"                          // thẻ HTML output
    value={ heading }                      // attribute value
    onChange={ val => setAttributes( { heading: val } ) }
    placeholder={ __( 'Nhập tiêu đề...', 'my-site-blocks' ) }
    allowedFormats={ [ 'core/bold', 'core/italic' ] } // giới hạn format
/>

// Với paragraph (cho phép nhiều format hơn):
<RichText
    tagName="p"
    className="hero-desc"
    value={ description }
    onChange={ val => setAttributes( { description: val } ) }
    placeholder="Nhập mô tả..."
/>
```

**Cách 2: `TextControl` / `TextareaControl` — Chỉnh sửa qua Inspector sidebar**
> Dùng cho: Sub-label, URL, meta text, các trường không cần format

```jsx
// Trong InspectorControls:
<TextControl
    label={ __( 'Nhãn nút CTA', 'my-site-blocks' ) }
    value={ ctaLabel }
    onChange={ val => setAttributes( { ctaLabel: val } ) }
    help="Ví dụ: Xem dự án, Liên hệ ngay"
/>

<TextareaControl
    label={ __( 'Mô tả', 'my-site-blocks' ) }
    value={ description }
    rows={ 3 }
    onChange={ val => setAttributes( { description: val } ) }
/>
```

---

#### 3c. Pattern chỉnh sửa HÌNH ẢNH

Dùng `MediaUpload` + `MediaUploadCheck` để tích hợp với WordPress Media Library:

```jsx
// Trong InspectorControls — PanelBody "Hình ảnh":
<PanelBody title={ __( 'Hình ảnh', 'my-site-blocks' ) } initialOpen={ false }>
    <MediaUploadCheck>
        <MediaUpload
            onSelect={ media => setAttributes( {
                imageUrl: media.url,
                imageId:  media.id,
                imageAlt: media.alt || '',
            } ) }
            allowedTypes={ [ 'image' ] }   // chỉ cho phép chọn ảnh
            value={ imageId }               // ID ảnh đang chọn
            render={ ( { open } ) => (
                <div>
                    { imageUrl ? (
                        // Đã có ảnh → hiển thị preview + nút thay đổi/xóa
                        <>
                            <img
                                src={ imageUrl }
                                alt={ imageAlt }
                                style={ { width: '100%', borderRadius: 6, marginBottom: 8 } }
                            />
                            <Button
                                onClick={ open }
                                variant="secondary"
                                style={ { marginBottom: 6, width: '100%' } }
                            >
                                { __( '🔄 Thay đổi ảnh', 'my-site-blocks' ) }
                            </Button>
                            <Button
                                onClick={ () => setAttributes( { imageUrl: '', imageId: 0, imageAlt: '' } ) }
                                variant="link"
                                isDestructive
                                style={ { width: '100%' } }
                            >
                                { __( '🗑️ Xóa ảnh', 'my-site-blocks' ) }
                            </Button>
                        </>
                    ) : (
                        // Chưa có ảnh → nút chọn ảnh
                        <Button
                            onClick={ open }
                            variant="primary"
                            style={ { width: '100%' } }
                        >
                            { __( '📷 Chọn hình ảnh', 'my-site-blocks' ) }
                        </Button>
                    ) }
                </div>
            ) }
        />
    </MediaUploadCheck>
    { imageUrl && (
        <TextControl
            label={ __( 'Alt text (SEO)', 'my-site-blocks' ) }
            value={ imageAlt }
            onChange={ val => setAttributes( { imageAlt: val } ) }
            help="Mô tả ảnh cho screen reader và SEO"
        />
    ) }
</PanelBody>
```

---

#### 3d. Pattern URL Input

```jsx
// Trong InspectorControls — URL có autocomplete tìm post/page WP:
<p style={ { fontSize: 11, fontWeight: 600, textTransform: 'uppercase', color: '#757575', margin: '0 0 4px' } }>
    { __( 'Đường dẫn CTA', 'my-site-blocks' ) }
</p>
<URLInput
    value={ ctaUrl }
    onChange={ val => setAttributes( { ctaUrl: val } ) }
/>
```

---

#### 3e. Pattern tuỳ chỉnh MÀU SẮc (Color Customization)

Có 2 phương pháp chọn màu trong Gutenberg, tùy mức độ tích hợp với WordPress:

**Phương pháp 1 — `PanelColorSettings` (khưỳn cẩn)** 
> Dùng khi muốn kết nối với **palette màu WP** (có preset từ theme, tự động tạo CSS class)

Thêm vào `block.json` mục `supports`:
```json
"supports": {
    "html": false,
    "color": {
        "text":        true,
        "background":  true,
        "link":        false
    }
}
```

Khi bật `supports.color`, WordPress **tự động** thêm panel Color vào Inspector mà không cần viết code thêm. `get_block_wrapper_attributes()` sẽ tự inject `class` và `style` vào wrapper PHP.

**Phương pháp 2 — `PanelColorSettings` thủ công (flexibble hơn)**
> Dùng cho các màu custom: accent color, button color, card background, ...

Khai báo attributes trong `block.json`:
```json
"attributes": {
    "bgColor":      { "type": "string", "default": "" },
    "textColor":    { "type": "string", "default": "" },
    "accentColor":  { "type": "string", "default": "#C9933A" }
}
```

Trong `edit.jsx`:
```jsx
import {
    useBlockProps,
    InspectorControls,
    PanelColorSettings,  // ← Panel màu thiết kế sẵn WP UI
} from '@wordpress/block-editor';

export default function Edit( { attributes, setAttributes } ) {
    const { bgColor, textColor, accentColor } = attributes;

    const blockProps = useBlockProps( {
        style: {
            '--block-bg':     bgColor     || undefined,
            '--block-text':   textColor   || undefined,
            '--block-accent': accentColor || undefined,
        },
    } );

    return (
        <>
            <InspectorControls>
                {/* ← PanelColorSettings: tương tự nư Color panel mặc định của WP */}
                <PanelColorSettings
                    title={ __( 'Màu sắc', 'my-site-blocks' ) }
                    initialOpen={ false }
                    colorSettings={ [
                        {
                            label:     __( 'Màu nền', 'my-site-blocks' ),
                            value:     bgColor,
                            onChange:  val => setAttributes( { bgColor: val || '' } ),
                        },
                        {
                            label:     __( 'Màu chữ', 'my-site-blocks' ),
                            value:     textColor,
                            onChange:  val => setAttributes( { textColor: val || '' } ),
                        },
                        {
                            label:     __( 'Màu nhấn (accent)', 'my-site-blocks' ),
                            value:     accentColor,
                            onChange:  val => setAttributes( { accentColor: val || '#C9933A' } ),
                        },
                    ] }
                />
            </InspectorControls>

            {/* Preview: bind style vào wrapper thông qua CSS variables */}
            <div { ...blockProps }>
                {/* Các element con sử dụng var(--block-bg), var(--block-accent) trong CSS */}
            </div>
        </>
    );
}
```

**Phương pháp 3 — `ColorPalette` đơn giản (trong PanelBody thường)**
> Dùng khi chỉ cần chọn 1-2 màu đơn giản không cần full panel

```jsx
import { ColorPalette } from '@wordpress/components';

// Palette màu của project (thường đặt theme colors)
const COLORS = [
    { name: 'Gold',       color: '#C9933A' },
    { name: 'Navy',       color: '#101828' },
    { name: 'White',      color: '#FFFFFF' },
    { name: 'Light gray', color: '#F5F5F5' },
];

// Trong InspectorControls — PanelBody:
<PanelBody title={ __( 'Màu nền card', 'my-site-blocks' ) } initialOpen={ false }>
    <ColorPalette
        colors={ COLORS }
        value={ cardBgColor }
        onChange={ val => setAttributes( { cardBgColor: val || '' } ) }
        disableCustomColors={ false }  // cho phép nhập hex thủ công
    />
</PanelBody>
```

**Dùng CSS variables trong `style.css` để apply màu:**
```css
/* Bind CSS variables vào block wrapper */
.wp-block-my-site-hero {
    background-color: var( --block-bg,     #101828 );   /* fallback */
    color:            var( --block-text,   #FFFFFF );
}

.wp-block-my-site-hero .btn-gold {
    background-color: var( --block-accent, #C9933A );
    color:            #fff;
}
```

**Trong `render.php` — inject inline style:**
```php
$bg_color     = esc_attr( $attributes['bgColor']     ?? '' );
$text_color   = esc_attr( $attributes['textColor']   ?? '' );
$accent_color = esc_attr( $attributes['accentColor'] ?? '#C9933A' );

// Build inline style string
$style_parts = [];
if ( $bg_color )     $style_parts[] = "--block-bg: $bg_color";
if ( $text_color )   $style_parts[] = "--block-text: $text_color";
if ( $accent_color ) $style_parts[] = "--block-accent: $accent_color";

$inline_style = $style_parts ? implode( '; ', $style_parts ) : '';

// Merge vào wrapper attributes
$wrapper_attr = get_block_wrapper_attributes(
    $inline_style ? [ 'style' => $inline_style ] : []
);
?>
<div <?php echo $wrapper_attr; ?>>
    ...
</div>
```

**Bảng chọn phương pháp:**

| Trường hợp | Phương pháp | Lý do |
|---|---|---|
| Phần nền và chữ block | `supports.color` | Tự động, không cần code |
| Màu nhấn (accent, button) | `PanelColorSettings` | Có UI đẹp, 3+ màu cùng lúc |
| 1-2 màu đơn liếng | `ColorPalette` | nhẹ hơn, dễ đặt trong PanelBody |

---

#### 3f. Template `edit.jsx` hoàn chỉnh (Text + Image + Color)

```jsx
import {
    useBlockProps, InspectorControls, RichText,
    MediaUpload, MediaUploadCheck, URLInput, PanelColorSettings,
} from '@wordpress/block-editor';
import { PanelBody, TextControl, Button } from '@wordpress/components';
import { __ } from '@wordpress/i18n';

export default function Edit( { attributes, setAttributes } ) {
    const { heading, description, imageUrl, imageId, imageAlt,
            ctaLabel, ctaUrl, bgColor, textColor, accentColor } = attributes;

    const blockProps = useBlockProps( {
        style: {
            '--block-bg':     bgColor     || undefined,
            '--block-text':   textColor   || undefined,
            '--block-accent': accentColor || undefined,
        },
    } );

    return (
        <>
            {/* ── Inspector Sidebar ── */}
            <InspectorControls>
                <PanelBody title={ __( 'Nội dung', 'my-site-blocks' ) }>
                    <TextControl
                        label={ __( 'Nhãn nút', 'my-site-blocks' ) }
                        value={ ctaLabel }
                        onChange={ val => setAttributes( { ctaLabel: val } ) }
                    />
                    <p style={ { fontSize: 11, fontWeight: 600, textTransform: 'uppercase', color: '#757575', margin: '8px 0 4px' } }>
                        { __( 'Đường dẫn nút', 'my-site-blocks' ) }
                    </p>
                    <URLInput
                        value={ ctaUrl }
                        onChange={ val => setAttributes( { ctaUrl: val } ) }
                    />
                </PanelBody>

                <PanelBody title={ __( 'Hình ảnh', 'my-site-blocks' ) } initialOpen={ false }>
                    <MediaUploadCheck>
                        <MediaUpload
                            onSelect={ media => setAttributes( {
                                imageUrl: media.url,
                                imageId:  media.id,
                                imageAlt: media.alt || '',
                            } ) }
                            allowedTypes={ [ 'image' ] }
                            value={ imageId }
                            render={ ( { open } ) => (
                                <div>
                                    { imageUrl ? (
                                        <>
                                            <img src={ imageUrl } alt={ imageAlt } style={ { width: '100%', borderRadius: 6, marginBottom: 8 } } />
                                            <Button onClick={ open } variant="secondary" style={ { marginBottom: 6, width: '100%' } }>
                                                { __( '🔄 Thay đổi ảnh', 'my-site-blocks' ) }
                                            </Button>
                                            <Button onClick={ () => setAttributes( { imageUrl: '', imageId: 0, imageAlt: '' } ) } variant="link" isDestructive style={ { width: '100%' } }>
                                                { __( '🗑️ Xóa ảnh', 'my-site-blocks' ) }
                                            </Button>
                                        </>
                                    ) : (
                                        <Button onClick={ open } variant="primary" style={ { width: '100%' } }>
                                            { __( '📷 Chọn hình ảnh', 'my-site-blocks' ) }
                                        </Button>
                                    ) }
                                </div>
                            ) }
                        />
                    </MediaUploadCheck>
                    { imageUrl && (
                        <TextControl
                            label={ __( 'Alt text (SEO)', 'my-site-blocks' ) }
                            value={ imageAlt }
                            onChange={ val => setAttributes( { imageAlt: val } ) }
                        />
                    ) }
                </PanelBody>

                {/* ← Panel màu sắc — PanelColorSettings */}
                <PanelColorSettings
                    title={ __( 'Màu sắc', 'my-site-blocks' ) }
                    initialOpen={ false }
                    colorSettings={ [
                        {
                            label:    __( 'Màu nền', 'my-site-blocks' ),
                            value:    bgColor,
                            onChange: val => setAttributes( { bgColor: val || '' } ),
                        },
                        {
                            label:    __( 'Màu chữ', 'my-site-blocks' ),
                            value:    textColor,
                            onChange: val => setAttributes( { textColor: val || '' } ),
                        },
                        {
                            label:    __( 'Màu nhấn (accent)', 'my-site-blocks' ),
                            value:    accentColor,
                            onChange: val => setAttributes( { accentColor: val || '' } ),
                        },
                    ] }
                />
            </InspectorControls>

            {/* ── Block Preview (inline editable) ── */}
            <div { ...blockProps }>
                { imageUrl && (
                    <img src={ imageUrl } alt={ imageAlt } className="block-image" />
                ) }

                <RichText
                    tagName="h2"
                    className="block-heading"
                    value={ heading }
                    onChange={ val => setAttributes( { heading: val } ) }
                    placeholder={ __( 'Tiêu đề...', 'my-site-blocks' ) }
                    allowedFormats={ [ 'core/bold', 'core/italic' ] }
                />

                <RichText
                    tagName="p"
                    className="block-desc"
                    value={ description }
                    onChange={ val => setAttributes( { description: val } ) }
                    placeholder={ __( 'Mô tả...', 'my-site-blocks' ) }
                />

                <a href={ ctaUrl } className="btn btn-gold">{ ctaLabel }</a>
            </div>
        </>
    );
}
```

**Quy tắc bắt buộc:**
- `useBlockProps()` phải được gán vào wrapper div
- Dùng `RichText` cho heading / paragraph chính — cho phép inline edit
- Dùng `TextControl` trong Inspector cho text phụ (label, alt, meta...)
- Luôn khai báo **cả** `imageUrl` + `imageId` + `imageAlt` khi dùng MediaUpload
- Luôn có nút **Xóa ảnh** để user có thể reset
- Luôn có `PanelColorSettings` với ít nhất **3 màu**: nền, chữ, accent
- CSS variables `--block-bg`, `--block-text`, `--block-accent` phải được bind vào `useBlockProps()` style
- `render.php` phải inject CSS variables qua `get_block_wrapper_attributes( [ 'style' => ... ] )`

---

### Bước 4 — Tạo `render.php`

Chuyển đổi HTML gốc sang PHP template, render value từ `$attributes`:

**Quy tắc bắt buộc:**
1. Luôn gọi `get_block_wrapper_attributes()` trên thẻ wrapper
2. `esc_html()` — mọi text output
3. `esc_url()` — mọi URL (href, src)
4. `esc_attr()` — mọi HTML attribute (alt, class động)
5. `wp_kses_post()` — khi output có thể chứa HTML tags (RichText value)
6. Dùng `?? ''` hoặc `?? '#'` để fallback an toàn
7. Kiểm tra ảnh bằng `if ( $attributes['imageUrl'] ?? '' ) :` trước khi render `<img>`

**Template render.php — Text + Image:**

```php
<?php
/**
 * Block: {Block Title}
 * @var array    $attributes Block attributes
 * @var WP_Block $block      Block instance
 */
$wrapper_attributes = get_block_wrapper_attributes();
$heading     = esc_html( $attributes['heading']     ?? '' );
$description = wp_kses_post( $attributes['description'] ?? '' ); // RichText → có HTML
$image_url   = esc_url(  $attributes['imageUrl']    ?? '' );
$image_alt   = esc_attr( $attributes['imageAlt']    ?? '' );
$cta_label   = esc_html( $attributes['ctaLabel']    ?? 'Xem thêm' );
$cta_url     = esc_url(  $attributes['ctaUrl']      ?? '#' );
?>
<div <?php echo $wrapper_attributes; ?>>

    <?php if ( $image_url ) : ?>
    <img src="<?php echo $image_url; ?>"
         alt="<?php echo $image_alt; ?>"
         class="block-image"
         loading="lazy" />
    <?php endif; ?>

    <?php if ( $heading ) : ?>
    <h2 class="block-heading"><?php echo $heading; ?></h2>
    <?php endif; ?>

    <?php if ( $description ) : ?>
    <p class="block-desc"><?php echo $description; ?></p>
    <?php endif; ?>

    <a href="<?php echo $cta_url; ?>" class="btn btn-gold">
        <?php echo $cta_label; ?>
    </a>

</div>
```

**Xử lý REPEATER (array) với image:**
```php
<?php foreach ( $attributes['items'] ?? [] as $item ) :
    $item_img   = esc_url(  $item['imageUrl'] ?? '' );
    $item_alt   = esc_attr( $item['imageAlt'] ?? '' );
    $item_title = esc_html( $item['title']    ?? '' );
?>
<div class="item">
    <?php if ( $item_img ) : ?>
    <img src="<?php echo $item_img; ?>" alt="<?php echo $item_alt; ?>" />
    <?php endif; ?>
    <h3><?php echo $item_title; ?></h3>
</div>
<?php endforeach; ?>
```

---

### Bước 5 — Tạo `style.css`

**Quy tắc đặt tên class:**
- Block wrapper: `.wp-block-{namespace}-{block-slug}`
  - Ví dụ: `.wp-block-my-site-hero`
- Namespace = prefix với `/` đổi thành `-`, `_` đổi thành `-`
- Block slug = slug trong `block.json` name sau dấu `/`

**Template:**
```css
/* =========================================
   Block: {Block Title}
   Scope: .wp-block-{namespace}-{block-slug}
   ========================================= */

/* ── CSS Variables — được inject từ edit.jsx / render.php ── */
.wp-block-{namespace}-{block-slug} {
    --block-bg:     #101828;   /* mặc định, bị override bởi user-chosen color */
    --block-text:   #FFFFFF;
    --block-accent: #C9933A;

    background-color: var( --block-bg );
    color:            var( --block-text );
}

/* Nút /link dùng màu accent */
.wp-block-{namespace}-{block-slug} .btn-gold,
.wp-block-{namespace}-{block-slug} .btn-accent {
    background-color: var( --block-accent );
    border-color:     var( --block-accent );
    color:            #fff;
}

/* Image */
.wp-block-{namespace}-{block-slug} .block-image {
    width: 100%;
    height: auto;
    object-fit: cover;
    border-radius: 12px;
}

/* RichText editor — style cho block trong editor */
.wp-block-{namespace}-{block-slug} .wp-block-rich-text:focus {
    outline: 2px dashed var( --block-accent, #C9933A );
    outline-offset: 2px;
}

/* Inner elements — dùng descendant selector */
.wp-block-{namespace}-{block-slug} .{inner-class} {
    /* styles */
}

/* Responsive */
@media ( max-width: 768px ) {
    .wp-block-{namespace}-{block-slug} {
        /* mobile styles */
    }
}

@media ( max-width: 480px ) {
    .wp-block-{namespace}-{block-slug} {
        /* small mobile styles */
    }
}
```

**Quy tắc bắt buộc:**
- **KHÔNG** dùng bare selectors (`h1 {}`, `p {}`, `a {}`, `img {}`)
- **TẤT CẢ** rules phải có `.wp-block-{namespace}-{block-slug}` làm prefix
- Giữ nguyên tên class con từ HTML gốc (`.hero-container`, `.hero-title`, ...)

---

## Bảng tham chiếu nhanh — Text, Image & Color

| Loại nội dung | Attribute type | Edit component | render.php escape |
|---|---|---|
| Tiêu đề chính | `string` | `RichText tagName="h1/h2"` | `esc_html()` |
| Đoạn văn | `string` | `RichText tagName="p"` | `wp_kses_post()` |
| Label / Tag | `string` | `TextControl` | `esc_html()` |
| URL / Link | `string` | `URLInput` | `esc_url()` |
| Image URL | `string` | `MediaUpload` (imageUrl) | `esc_url()` |
| Image ID | `number` | `MediaUpload` (imageId) | *(không output)* |
| Image Alt | `string` | `TextControl` (imageAlt) | `esc_attr()` |
| Ẩn/Hiện | `boolean` | `ToggleControl` | `if ($attr)` |
| Danh sách | `array` | Vòng lặp map/forEach | `foreach` PHP |
| **Màu nền** | `string` | `PanelColorSettings` (bgColor) | `esc_attr()` + CSS var |
| **Màu chữ** | `string` | `PanelColorSettings` (textColor) | `esc_attr()` + CSS var |
| **Màu accent** | `string` | `PanelColorSettings` (accentColor) | `esc_attr()` + CSS var |
| **Màu đơn** | `string` | `ColorPalette` | `esc_attr()` + CSS var |

---

## Cấu trúc thư mục output

```
src/blocks/{block-slug}/
├── block.json     ← Tạo ở Bước 1
├── index.js       ← Tạo ở Bước 2
├── edit.jsx       ← Tạo ở Bước 3
├── render.php     ← Tạo ở Bước 4
└── style.css      ← Tạo ở Bước 5
```

---

## Checklist kiểm tra trước khi hoàn thành

- [ ] `block.json`: `apiVersion: 3`, có `"render": "file:./render.php"`, category khớp plugin
- [ ] `block.json`: IMAGE attributes khai báo đủ `imageUrl` (string) + `imageId` (number) + `imageAlt` (string)
- [ ] `block.json`: COLOR attributes khai báo: `bgColor`, `textColor`, `accentColor` (type: string)
- [ ] `index.js`: `save: () => null`
- [ ] `edit.jsx`: `useBlockProps()` trên wrapper, tất cả attributes được destructure
- [ ] `edit.jsx`: `useBlockProps( { style: { '--block-bg': bgColor, ... } } )` để bind CSS variables
- [ ] `edit.jsx`: `RichText` cho heading/paragraph chính; `TextControl` cho meta text
- [ ] `edit.jsx`: `MediaUpload` có nút Chọn, Thay đổi và **Xóa ảnh**
- [ ] `edit.jsx`: `URLInput` cho tất cả link URL
- [ ] `edit.jsx`: `PanelColorSettings` có ít nhất 3 màu (bgColor, textColor, accentColor)
- [ ] `render.php`: `get_block_wrapper_attributes( [ 'style' => $inline_style ] )` inject CSS variables
- [ ] `render.php`: `esc_html()` / `wp_kses_post()` / `esc_url()` / `esc_attr()` đúng chỗ
- [ ] `render.php`: `<img>` chỉ render khi `imageUrl` không rỗng
- [ ] `style.css`: Định nghĩa `--block-bg`, `--block-text`, `--block-accent` với fallback values
- [ ] `style.css`: Không có bare selectors, tất cả scoped vào block wrapper class

---

## Ghi chú về workflow 2-phase

Skill này là **Phase 2** trong workflow:
```
[HTML Input]
    → html-analyzer (Phase 1: Phân tích)
    → gutenberg-block-builder (Phase 2: Tạo block files)
    → plugin-exporter (Phase 3: Build & Export .zip)
    → [Upload lên WordPress]
```
