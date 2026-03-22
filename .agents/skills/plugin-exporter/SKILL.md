---
name: plugin-exporter
description: Build và đóng gói toàn bộ WordPress Plugin thành file .zip sẵn sàng upload lên WordPress, bao gồm tạo plugin.php, package.json, chạy build và tạo archive.
---

# Skill: Plugin Exporter

## Mục tiêu

Sau khi tất cả blocks đã được tạo bởi skill `gutenberg-block-builder`, skill này:
1. Kiểm tra và tạo (nếu chưa có) file `plugin.php`, `package.json`
2. Chạy `npm install` + `npm run build`
3. Gộp tất cả file cần thiết thành một thư mục `dist/{plugin-slug}/`
4. Nén thành file `dist/{plugin-slug}.zip` sẵn sàng upload WordPress

---

## Tiền điều kiện

- **Đã chạy** skill `gutenberg-block-builder` → có sẵn các block trong `src/blocks/`
- **Node.js / npm** đã được cài đặt
- **Plugin prefix** đã xác định (ví dụ: `my-site`)
- **Plugin slug** = tên thư mục plugin (ví dụ: `webtop-blocks`)

---

## Quy trình Export (Từng bước)

---

### Bước 1 — Kiểm tra & Tạo `plugin.php`

Kiểm tra xem `plugin.php` đã tồn tại chưa. Nếu chưa có, tạo theo template chuẩn:

```php
<?php
/**
 * Plugin Name: {Client Name} Blocks
 * Plugin URI:  https://example.com
 * Description: Custom Gutenberg blocks cho {client-slug}.
 * Version:     1.0.0
 * Author:      {Author Name}
 * Text Domain: {plugin-slug}
 * License:     GPL-2.0-or-later
 */

if ( ! defined( 'ABSPATH' ) ) exit;

define( '{PREFIX}_PREFIX', '{prefix}' );
define( '{PREFIX}_DIR',    plugin_dir_path( __FILE__ ) );
define( '{PREFIX}_URL',    plugin_dir_url( __FILE__ ) );

// Auto-register tất cả blocks trong build/blocks/
function {prefix_fn}_register_blocks() {
    $blocks_dir = {PREFIX}_DIR . 'build/blocks/';
    $block_dirs = glob( $blocks_dir . '*/', GLOB_ONLYDIR );
    if ( ! $block_dirs ) return;
    foreach ( $block_dirs as $block_dir ) {
        if ( file_exists( $block_dir . 'block.json' ) ) {
            register_block_type( $block_dir );
        }
    }
}
add_action( 'init', '{prefix_fn}_register_blocks' );

// Đăng ký block category tùy chỉnh
function {prefix_fn}_block_category( $categories ) {
    return array_merge( [ [
        'slug'  => '{prefix}-blocks',
        'title' => __( 'Custom Blocks', '{plugin-slug}' ),
        'icon'  => 'layout',
    ] ], $categories );
}
add_filter( 'block_categories_all', '{prefix_fn}_block_category', 10, 2 );
```

**Quy tắc điền:**
| Placeholder | Ví dụ |
|---|---|
| `{Client Name}` | `Webtop` |
| `{client-slug}` | `webtop` |
| `{prefix}` | `my-site` |
| `{PREFIX}` | `MY_SITE` (uppercase, dấu `-` → `_`) |
| `{prefix_fn}` | `my_site` (dấu `-` → `_`) |
| `{plugin-slug}` | `webtop-blocks` |
| `{Author Name}` | Tên tác giả |

---

### Bước 2 — Kiểm tra & Tạo `package.json`

Kiểm tra xem `package.json` đã tồn tại chưa. Nếu chưa, tạo:

```json
{
  "name": "{plugin-slug}",
  "version": "1.0.0",
  "description": "Custom Gutenberg blocks for {client-slug}",
  "scripts": {
    "build":   "wp-scripts build $(find src/blocks -name 'index.js' | sed 's|src/blocks|src/blocks|' | tr '\\n' ' ')",
    "start":   "wp-scripts start",
    "lint:js": "wp-scripts lint-js"
  },
  "devDependencies": {
    "@wordpress/scripts": "^30.0.0"
  }
}
```

> **Lưu ý:** `@wordpress/scripts` tự wrap Webpack, Babel, React — không cần cấu hình thêm.

---

### Bước 3 — Tạo `webpack.config.js` (nếu cần nhiều entry points)

`@wordpress/scripts` auto-detect entry point là `src/index.js` hoặc `src/blocks/*/index.js`.  
Nếu cần override, tạo file:

```javascript
const defaultConfig = require( '@wordpress/scripts/config/webpack.config' );
const path = require( 'path' );
const glob = require( 'glob' );

// Tự động tìm tất cả index.js trong src/blocks/
const entries = {};
glob.sync( './src/blocks/*/index.js' ).forEach( file => {
    const blockName = file.match( /src\/blocks\/([^/]+)\/index\.js/ )[ 1 ];
    entries[ `blocks/${ blockName }/index` ] = path.resolve( __dirname, file );
} );

module.exports = {
    ...defaultConfig,
    entry: entries,
    output: {
        path: path.resolve( __dirname, 'build' ),
        filename: '[name].js',
    },
};
```

---

### Bước 4 — Cài dependencies và Build

Chạy lần lượt:

```bash
# Bước 4a: Cài packages
npm install

# Bước 4b: Build production
npm run build
```

**Kết quả mong đợi sau build:**
```
build/
└── blocks/
    ├── hero/
    │   ├── index.js         ← Compiled JS
    │   ├── index.asset.php  ← Auto-generated dependency file
    │   ├── style.css        ← Compiled CSS
    │   └── block.json       ← Copied từ src/
    ├── navbar/
    │   └── ...
    └── {block-slug}/
        └── ...
```

> **Quan trọng:** `wp-scripts build` KHÔNG tự copy `render.php`. Phải copy thủ công ở Bước 5.

---

### Bước 5 — Copy `render.php` vào `build/`

Sau khi build xong, copy tất cả `render.php` từ `src/` sang `build/`:

```bash
# Windows PowerShell
Get-ChildItem -Path "src\blocks" -Recurse -Filter "render.php" | ForEach-Object {
    $destDir = $_.DirectoryName -replace "\\src\\blocks\\", "\build\blocks\"
    if (-not (Test-Path $destDir)) { New-Item -ItemType Directory -Path $destDir -Force }
    Copy-Item $_.FullName -Destination $destDir -Force
}
```

```bash
# Linux / macOS
find src/blocks -name "render.php" | while read f; do
    dest="${f/src\/blocks/build\/blocks}"
    mkdir -p "$(dirname "$dest")"
    cp "$f" "$dest"
done
```

**Hoặc dùng npm script** (thêm vào `package.json`):

```json
"scripts": {
    "copy:php": "node -e \"const fs=require('fs'),path=require('path'),glob=require('glob');glob.sync('src/blocks/*/render.php').forEach(f=>{const d=f.replace('src/blocks','build/blocks');fs.mkdirSync(path.dirname(d),{recursive:true});fs.copyFileSync(f,d);console.log('Copied:',d)})\"",
    "build": "wp-scripts build && npm run copy:php"
}
```

---

### Bước 6 — Tạo thư mục `dist/` và gom file

Tạo cấu trúc thư mục deploy:

```
dist/
└── {plugin-slug}/
    ├── plugin.php         ← từ project root
    ├── build/             ← từ build/ (sau npm run build)
    │   └── blocks/
    │       └── {block}/
    │           ├── index.js
    │           ├── index.asset.php
    │           ├── style.css
    │           ├── block.json
    │           └── render.php
    └── README.md          ← (tuỳ chọn)
```

**PowerShell script:**

```powershell
$slug = "{plugin-slug}"
$dist = "dist\$slug"

# Xoá dist cũ nếu có
if (Test-Path $dist) { Remove-Item $dist -Recurse -Force }
New-Item -ItemType Directory -Path $dist -Force | Out-Null

# Copy plugin.php
Copy-Item "plugin.php" "$dist\plugin.php"

# Copy build/
Copy-Item "build" "$dist\build" -Recurse

Write-Host "✅ dist/$slug/ đã sẵn sàng"
```

---

### Bước 7 — Nén thành file `.zip`

```powershell
$slug = "{plugin-slug}"
Compress-Archive -Path "dist\$slug" -DestinationPath "dist\$slug.zip" -Force
Write-Host "✅ Đã tạo: dist\$slug.zip"
```

```bash
# Linux / macOS
cd dist && zip -r {plugin-slug}.zip {plugin-slug}/ && cd ..
echo "✅ dist/{plugin-slug}.zip created"
```

---

### Bước 8 — Kiểm tra trước khi upload

Trước khi upload lên WordPress, kiểm tra:

| Hạng mục | Kiểm tra |
|---|---|
| `plugin.php` | Có header `Plugin Name:` không? |
| `build/blocks/*/block.json` | `apiVersion: 3`, có `"render": ...` không? |
| `build/blocks/*/render.php` | Đã copy thành công không? |
| `build/blocks/*/index.asset.php` | File tồn tại (do wp-scripts tạo) không? |
| `build/blocks/*/style.css` | Tồn tại không? |
| File `.zip` | Giải nén thử → thư mục tên đúng slug không? |

---

## Cấu trúc output cuối cùng

```
dist/
├── {plugin-slug}/          ← Upload folder này lên WordPress
│   ├── plugin.php
│   └── build/
│       └── blocks/
│           ├── hero/
│           ├── navbar/
│           ├── search-bar/
│           └── ...
└── {plugin-slug}.zip       ← Upload file này lên WP Admin
```

---

## Upload lên WordPress

Sau khi có file `.zip`:

1. Vào **WordPress Admin → Plugins → Add New → Upload Plugin**
2. Chọn file `{plugin-slug}.zip`
3. Nhấn **Install Now** → **Activate Plugin**
4. Vào **Gutenberg Editor** → Block Inserter → tìm category **"Custom Blocks"**

---

## Ghi chú quan trọng

- **Không commit** thư mục `build/` và `dist/` lên Git (đã trong `.gitignore`)
- **Version bump**: Trước mỗi export, cập nhật `Version:` trong `plugin.php` và `"version"` trong `package.json`
- **Nếu cần hot-reload** (trong development): dùng `npm run start` thay vì `npm run build`
- **Multisite**: Plugin hoạt động bình thường, chỉ cần network-activate
