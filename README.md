<div align="center">

# Rockbox Minimal theme

[![release](https://img.shields.io/github/v/release/nhphuc09/rockbox-minimal-theme?label=release&color=141414)](https://github.com/nhphuc09/rockbox-minimal-theme/releases/latest)
[![downloads](https://img.shields.io/github/downloads/nhphuc09/rockbox-minimal-theme/total?label=downloads&color=brightgreen)](https://github.com/nhphuc09/rockbox-minimal-theme/releases)
[![license](https://img.shields.io/github/license/nhphuc09/rockbox-minimal-theme?label=license&color=555)](LICENSE)
[![device](https://img.shields.io/badge/iPod%20Video%20%26%20Classic-Rockbox-141414)](https://www.rockbox.org/)
[![screen](https://img.shields.io/badge/screen-320×240-141414)](#)
[![font](https://img.shields.io/badge/font-Plus%20Jakarta%20Sans-8C8A84)](#)
[![vietnamese](https://img.shields.io/badge/Tiếng%20Việt-supported-D64034)](#)

[![English](https://img.shields.io/badge/🇬🇧-English-141414?style=for-the-badge)](#english)
[![Tiếng Việt](https://img.shields.io/badge/🇻🇳-Tiếng%20Việt-8C8A84?style=for-the-badge)](#tiếng-việt)

![Preview](assets/preview.png)

</div>

---

## English

A quiet, typographic Rockbox theme for **iPods with a 320×240 screen** (iPod Video 5/5.5G and iPod Classic): a plain background, one typeface, hairlines instead of boxes and a 20 px margin everywhere.

### Features

- **One typeface**: Plus Jakarta Sans in four sizes, with Vietnamese.
- **Three tones**: text, muted grey and hairlines. Red only appears when the battery is low.
- **Now Playing**: square album art without a frame, title, artist and album beside it, a hairline progress bar, and flat controls. Shuffle and repeat are grey when off and solid when on.
- **Effects**: a hairline volume popup with dB, and a `Next: …` line in the last 15 seconds of a track.
- **Menus**: bold page title, an inverted selected row, and a mini player made of a thin progress line, the track, the artist and a small play glyph. It hides when nothing is playing.
- **Status corner**: a lock when Hold is on, the time, a bolt while charging and an outline battery that fills with the real level.
- **USB, Quick settings and Pitch** screens have their own design. The USB screen is drawn as one image, because Rockbox closes the font files while USB is connected.
- **2 variants**:

| Theme | Colours |
|---|---|
| `minimal` | off-white paper, black text |
| `minimal-dark` | near-black, white text |

![Dark variant](assets/dark.png)

### Installation

1. Download `rockbox-minimal-theme.zip` from the [latest release](https://github.com/nhphuc09/rockbox-minimal-theme/releases/latest), or copy the `.rockbox` folder from this repository.
2. Extract it to the **root** of your iPod. The `.rockbox` folder merges into your existing `.rockbox` folder.
3. On the iPod: **Settings → Theme Settings → Browse Theme Files** → pick `minimal` or `minimal-dark`.

For album art, put a `cover.jpg` in the album folder or embed the art in the music files. Use baseline JPEG, not progressive.

---

## Tiếng Việt

Theme Rockbox **tối giản** cho **iPod màn hình 320×240** (iPod Video 5/5.5G và iPod Classic): nền trơn, một font chữ, đường mảnh thay cho khung viền và lề 20px đều mọi phía.

### Tính năng

- **Một font chữ**: Plus Jakarta Sans với 4 cỡ, có đủ tiếng Việt.
- **Ba tông màu**: chữ chính, chữ xám nhạt và đường mảnh. Màu đỏ chỉ xuất hiện khi pin yếu.
- **Màn hình đang phát**: ảnh bìa vuông không viền, tên bài, nghệ sĩ và album bên cạnh, thanh tiến trình là một đường mảnh, nút điều khiển phẳng. Nút trộn bài và lặp lại màu xám khi tắt, đậm khi bật.
- **Hiệu ứng**: popup âm lượng dạng đường mảnh kèm số dB, và dòng `Next: …` trong 15 giây cuối bài.
- **Menu**: tiêu đề trang chữ đậm, dòng đang chọn đảo màu, mini player chỉ gồm đường tiến trình mảnh, tên bài, nghệ sĩ và nút play nhỏ, tự ẩn khi không phát nhạc.
- **Góc trạng thái**: ổ khoá khi gạt Hold, giờ, tia sét khi sạc và pin dạng khung viền mảnh đầy theo mức pin thật.
- **Màn hình USB, Quick settings và Pitch** có giao diện riêng. Màn hình USB là một ảnh vẽ sẵn, vì khi cắm USB Rockbox tắt việc đọc font.
- **2 bản màu**:

| Theme | Màu |
|---|---|
| `minimal` | nền giấy trắng ngà, chữ đen |
| `minimal-dark` | nền gần đen, chữ trắng |

![Bản tối](assets/dark.png)

### Cài đặt

1. Tải `rockbox-minimal-theme.zip` ở [bản phát hành mới nhất](https://github.com/nhphuc09/rockbox-minimal-theme/releases/latest), hoặc chép thư mục `.rockbox` trong repo này.
2. Giải nén vào **thư mục gốc** của iPod. Thư mục `.rockbox` sẽ gộp vào thư mục `.rockbox` có sẵn.
3. Trên iPod: **Settings → Theme Settings → Browse Theme Files** → chọn `minimal` hoặc `minimal-dark`.

Ảnh bìa: đặt `cover.jpg` trong thư mục album hoặc nhúng ảnh vào file nhạc. Dùng JPEG baseline, không dùng progressive.

---

## License · Giấy phép

- Theme files: [MIT](LICENSE). · File theme: [MIT](LICENSE).
- Fonts in `.rockbox/fonts` are built from [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) and stay under the SIL Open Font License 1.1, see [`JakartaSans-OFL.txt`](.rockbox/fonts/JakartaSans-OFL.txt). · Các font được dựng từ Plus Jakarta Sans và giữ giấy phép SIL Open Font License 1.1.
