<p align="center">
  <img src="docs/icon.png" alt="Biểu tượng Dimusiz" width="96" height="96">
</p>

<h1 align="center">Dimusiz</h1>

<p align="center">App nghe nhạc cho Windows, lấy nhạc từ YouTube Music.<br>Mở lên là nghe, không cần tạo tài khoản.</p>

<p align="center">
  <a href="https://github.com/nguyenlamduy11-del/dimusiz/releases/latest">
    <img src="https://img.shields.io/badge/T%E1%BA%A3i%20cho%20Windows-7c5cff?style=for-the-badge&logoColor=white" alt="Tải Dimusiz cho Windows" height="48">
  </a>
</p>

<p align="center"><a href="#cài-đặt">Hướng dẫn cài đặt</a> &nbsp; <a href="#english">English below</a></p>

![Trang chủ Dimusiz, cột bên phải hiện bài đang phát, album và nghệ sĩ](docs/home.jpg)

## Dimusiz là gì

Dimusiz bắt đầu từ một nhu cầu đơn giản: một chỗ nghe nhạc gọn gàng trên máy tính, giữ được playlist của mình và chia sẻ được cho bạn bè. Playlist, bài đã thích và lịch sử nghe nằm ngay trên máy bạn.

## Có gì trong app

### Biết mình đang nghe gì

Cột bên phải hiện bài đang phát, album, đôi nét về nghệ sĩ và những bài sắp tới. Bấm vào album hoặc nghệ sĩ để mở trang của họ.

![Trang nghệ sĩ, cột bên phải hiện album của bài đang phát](docs/artist.jpg)

### Tự sắp hàng chờ và playlist

Mở hàng chờ để đổi thứ tự hoặc bỏ bớt bài. Danh sách playlist bên trái xem được theo dòng hoặc theo ô ảnh lớn. Khi bạn phát một bài lẻ, app tự nối thêm những bài cùng kiểu.

![Trang playlist, cột bên phải hiện hàng chờ](docs/playlist.jpg)

### Lời bài hát chạy theo nhạc

Bấm vào một câu để nhảy tới đúng đoạn đó. Lời lấy từ kho LRCLIB, nên có bài sẽ chưa có lời.

![Lời bài hát, câu đang hát được làm sáng](docs/lyrics.jpg)

### Tìm bài hát, album, nghệ sĩ

Kết quả gồm cả bản phát hành chính thức lẫn bản thu chỉ có dạng video.

![Kết quả tìm kiếm](docs/search.jpg)

### Mang playlist từ Spotify sang

Dán link một playlist hoặc album công khai, app tìm từng bài và tạo playlist mới cho bạn. Playlist riêng tư thì app không đọc được.

![Trang cài đặt với mục nhập playlist từ Spotify](docs/settings.jpg)

## Cài đặt

Cần Windows 10 trở lên, bản 64 bit. Các hình dưới đây là hình minh hoạ, cửa sổ trên máy bạn có thể khác đôi chút. Máy dùng tiếng Việt có thể hiện tên nút bằng tiếng Việt.

### Bước 1: Tải file cài đặt

Mở [trang tải Dimusiz](https://github.com/nguyenlamduy11-del/dimusiz/releases/latest), kéo xuống mục **Assets** rồi bấm vào file có đuôi `.exe`. Các file còn lại không cần tải.

<img src="docs/cai-1.png" width="560" alt="Mục Assets, dòng Dimusiz-Setup đuôi .exe được đánh dấu là dòng cần bấm">

Nếu trình duyệt Edge báo file này ít người tải: bấm dấu ba chấm cạnh file, chọn **Keep**, bấm **Show more**, rồi chọn **Keep anyway**.

### Bước 2: Mở file và cho phép chạy

Mở file vừa tải trong thư mục Downloads. Windows có thể hiện một bảng xanh. Bảng này hiện vì Dimusiz chưa có chữ ký số, tức là Windows chưa biết ai làm ra app. Chỉ bấm tiếp khi bạn tải file từ đúng trang này.

Bấm chữ **More info**:

<img src="docs/cai-2.png" width="560" alt="Bảng xanh Windows protected your PC, chữ More info được đánh dấu">

Rồi bấm nút **Run anyway** vừa hiện ra:

<img src="docs/cai-3.png" width="560" alt="Bảng xanh sau khi bấm More info, nút Run anyway được đánh dấu">

### Bước 3: Cài đặt

1. Chọn **Only for me**, rồi bấm **Next** (Tiến).
2. Màn hình tiếp theo hỏi nơi lưu app. Để nguyên và bấm **Install** (Cài đặt).
3. Khi cài xong, bấm **Finish** (Hoàn thành). Dimusiz sẽ tự mở.

<img src="docs/cai-4.png" width="560" alt="Cửa sổ cài đặt, dòng Only for me và nút Next được đánh dấu">

### Cập nhật

Bạn chỉ cần cài một lần. App tự tải bản mới, khi tải xong sẽ hiện nút **Restart and update** để bạn bấm.

### Nếu không cài được

- **Không thấy nút Run anyway:** máy có thể đang bật Smart App Control của Windows 11, tính năng này chặn các app chưa có chữ ký số. Máy đó hiện chưa cài được Dimusiz. Đừng tắt tính năng bảo vệ này chỉ để cài app.
- **Máy của công ty hoặc trường học:** người quản lý máy có thể đã chặn việc cài app lạ. Hãy hỏi họ trước.
- **Lỗi khác:** chụp màn hình rồi gửi ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).

### Gỡ app

Mở **Settings** của Windows, vào **Apps**, tìm Dimusiz trong danh sách rồi chọn **Uninstall**.

## Cần biết trước

- Dimusiz còn mới và chưa được thử trên nhiều máy Windows. Gặp lỗi thì báo ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).
- App cần có mạng để phát nhạc.
- Vài bài app không tự phát được sẽ chuyển sang trình phát của YouTube.
- Khi YouTube thay đổi cách hoạt động, app có thể ngừng phát cho tới khi có bản cập nhật.
- Đây là app không chính thức, không do YouTube, Google hay Spotify làm ra hoặc bảo trợ. Ảnh bìa và tên bài trong ảnh chụp thuộc về chủ sở hữu của chúng.

## Ghi công

Dimusiz dùng các thư viện mã nguồn mở [YouTube.js](https://github.com/LuanRT/YouTube.js) và [BgUtils](https://github.com/LuanRT/BgUtils) của LuanRT, cùng [Electron](https://www.electronjs.org). Lời bài hát lấy từ [LRCLIB](https://lrclib.net). Giấy phép của từng thư viện nằm trong file [THIRD-PARTY.md](THIRD-PARTY.md).

---

<h2 id="english">English</h2>

Dimusiz is a music player for Windows that plays from YouTube Music. No account needed, and your library stays on your computer.

- A side column with the current song, its album, its artist and what comes next
- A queue you can reorder, playlists, liked songs and history
- Lyrics that follow the music, when LRCLIB has them
- Import of public Spotify playlists and albums
- Updates that download by themselves

**Install:** open the [latest release](https://github.com/nguyenlamduy11-del/dimusiz/releases/latest), download the `.exe` under Assets and run it (Windows 10 or later, 64 bit). If Windows shows "Windows protected your PC", choose More info, then Run anyway. The app is not code signed yet, so PCs with Smart App Control turned on may block it completely. In the installer, choose Only for me, then Next, Install and Finish.

Dimusiz is an unofficial player. It is not made or endorsed by YouTube, Google or Spotify.
