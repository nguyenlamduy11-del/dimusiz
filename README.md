<p align="center">
  <img src="docs/icon.png" alt="Biểu tượng Dimusiz" width="96" height="96">
</p>

<h1 align="center">Dimusiz</h1>

<p align="center">Nghe nhạc không quảng cáo trên Windows, lấy nhạc từ YouTube Music.<br>Mở lên là nghe, không cần tạo tài khoản.</p>

<p align="center">
  <a href="https://github.com/nguyenlamduy11-del/dimusiz/releases/latest">
    <img src="https://img.shields.io/badge/T%E1%BA%A3i%20cho%20Windows-7c5cff?style=for-the-badge&logoColor=white" alt="Tải Dimusiz cho Windows" height="48">
  </a>
</p>

<p align="center"><a href="#english">English below</a></p>

![Trang chủ Dimusiz, cột bên phải hiện bài đang phát, album và nghệ sĩ](docs/home.jpg)

## Dimusiz là gì

Dimusiz bắt đầu từ một nhu cầu đơn giản: một chỗ nghe nhạc gọn gàng trên máy tính, giữ được playlist của mình và chia sẻ được cho bạn bè. Playlist, bài đã thích và lịch sử nghe nằm ngay trên máy bạn.

## Có gì trong app

### Nghe nhạc không quảng cáo

Bài này nối bài kia, không có quảng cáo chen giữa. App cũng không gắn banner hay cửa sổ quảng cáo nào.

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

Cần Windows 10 trở lên, bản 64 bit.

1. Bấm nút **Tải cho Windows** ở trên. Trong trang mở ra, ở mục **Assets**, bấm vào file `Dimusiz-Setup-….exe`.
2. Mở file vừa tải. Nếu Windows hiện bảng "Windows protected your PC", bấm **More info** rồi **Run anyway**. Bảng này hiện vì app chưa có chữ ký số.
3. Từ đó về sau app tự kiểm tra bản mới. Khi tải xong, app hiện nút **Restart and update**.

## Cần biết trước

- Dimusiz còn mới và chưa được thử trên nhiều máy Windows. Gặp lỗi thì báo ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).
- App cần có mạng để phát nhạc.
- Vài bài app không tự phát được sẽ chuyển sang trình phát của YouTube. Lúc đó YouTube có thể chèn quảng cáo.
- Khi YouTube thay đổi cách hoạt động, app có thể ngừng phát cho tới khi có bản cập nhật.
- Đây là app không chính thức, không do YouTube, Google hay Spotify làm ra hoặc bảo trợ. Ảnh bìa và tên bài trong ảnh chụp thuộc về chủ sở hữu của chúng.

## Ghi công

Dimusiz dùng các thư viện mã nguồn mở [YouTube.js](https://github.com/LuanRT/YouTube.js) và [BgUtils](https://github.com/LuanRT/BgUtils) của LuanRT, cùng [Electron](https://www.electronjs.org). Lời bài hát lấy từ [LRCLIB](https://lrclib.net). Giấy phép của từng thư viện nằm trong file [THIRD-PARTY.md](THIRD-PARTY.md).

---

<h2 id="english">English</h2>

Dimusiz is a music player for Windows that plays from YouTube Music without ads. No account needed, and your library stays on your computer.

- No ads between songs. The few songs that fall back to YouTube's own player may still show them
- A side column with the current song, its album, its artist and what comes next
- A queue you can reorder, playlists, liked songs and history
- Lyrics that follow the music, when LRCLIB has them
- Import of public Spotify playlists and albums
- Updates that download by themselves

**Install:** open the [latest release](https://github.com/nguyenlamduy11-del/dimusiz/releases/latest), download the `.exe` under Assets and run it (Windows 10 or later, 64 bit). If Windows shows "Windows protected your PC", choose More info, then Run anyway. The app is not code signed yet.

Dimusiz is an unofficial player. It is not made or endorsed by YouTube, Google or Spotify.
