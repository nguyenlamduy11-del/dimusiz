<p align="center">
  <img src="docs/icon.png" alt="Biểu tượng Dimusiz" width="96" height="96">
</p>

<h1 align="center">Dimusiz</h1>

<p align="center">App nghe nhạc cho Windows, lấy nhạc từ YouTube Music.<br>Mở lên là nghe, không cần tạo tài khoản.</p>

<p align="center">
  <a href="https://github.com/nguyenlamduy11-del/dimusiz/releases/latest/download/Dimusiz-Setup.exe">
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

Bấm dấu cộng ở hàng bài hát hoặc thanh phát để thêm bài vào playlist, hoặc kéo bài thả vào playlist bên trái. Dưới mỗi playlist có ô tìm thêm bài. Hàng chờ thì kéo để đổi thứ tự. Khi bạn phát một bài lẻ, app tự nối thêm những bài cùng kiểu.

![Trang playlist, cột bên phải hiện hàng chờ](docs/playlist.jpg)

### Nghe toàn màn hình, lời chạy theo nhạc

Mở lời rồi bấm vào một câu để nhảy tới đúng đoạn đó. Lời lấy từ LRCLIB và LyricsPlus, nên có bài sẽ chưa có lời. Bạn cũng chỉnh được tốc độ phát và hẹn giờ tắt nhạc.

![Trình phát toàn màn hình với ảnh bìa lớn và câu đang hát](docs/lyrics.jpg)

### Tải về để nghe không cần mạng

Chọn **Tải về** trong menu của bài, hoặc tải cả album và playlist. Bài đã tải nằm ở mục **Đã tải** bên trái.

### Tìm bài hát, album, nghệ sĩ

Gõ vài chữ là app gợi ý bài hát và nghệ sĩ, bấm vào là nghe. Kết quả gồm cả bản phát hành chính thức lẫn bản thu chỉ có dạng video.

![Gợi ý bài hát và nghệ sĩ khi đang gõ tìm kiếm](docs/search.jpg)

### Mang playlist từ Spotify sang

Dán link một playlist hoặc album công khai, app tìm từng bài và tạo playlist mới cho bạn. Playlist riêng tư hoặc bài đã thích thì xuất ra file CSV ở exportify.app rồi chọn file đó trong app.

![Trang cài đặt với mục nhập playlist từ Spotify](docs/settings.jpg)

## Cài đặt

Cần Windows 10 trở lên, bản 64 bit. Các hình dưới đây là hình minh hoạ, cửa sổ trên máy bạn có thể khác đôi chút. Máy dùng tiếng Việt có thể hiện tên nút bằng tiếng Việt.

### Bước 1: Tải về

Bấm **[Tải Dimusiz](https://github.com/nguyenlamduy11-del/dimusiz/releases/latest/download/Dimusiz-Setup.exe)**. File `Dimusiz-Setup.exe` tự tải về máy.

Nếu trình duyệt Edge báo file này ít người tải: bấm dấu ba chấm cạnh file, chọn **Keep**, bấm **Show more**, rồi chọn **Keep anyway**.

### Bước 2: Mở file, bấm hai chỗ

Mở file vừa tải. Lần đầu cài, Windows thường hiện một bảng xanh như hình dưới. Windows hiện bảng này với những app mới, ít người tải và chưa mua chữ ký số. Nó có nghĩa là Windows chưa biết app này, không phải là đã tìm thấy virus. Chỉ bấm tiếp khi bạn tải file từ đúng trang này.

Bấm chữ **More info**:

<img src="docs/cai-2.png" width="560" alt="Bảng xanh Windows protected your PC, chữ More info được đánh dấu">

Rồi bấm nút **Run anyway** vừa hiện ra:

<img src="docs/cai-3.png" width="560" alt="Bảng xanh sau khi bấm More info, nút Run anyway được đánh dấu">

Nếu máy báo có virus hoặc phần mềm độc hại thì dừng lại, đừng cài, và báo cho mình ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).

### Bước 3: Chờ app tự mở

App tự cài, không hỏi gì thêm. Cài xong, Dimusiz tự mở và có biểu tượng ngoài màn hình.

### Cập nhật

Bạn chỉ phải làm các bước trên một lần. Từ bản 1.4.1, app tải bản mới trong lúc bạn đang dùng, rồi tự cài vào lần mở app tiếp theo. Bạn không phải bấm gì. Nếu máy không cho app tự cập nhật, app hiện nút **Tải file cài** để bạn tự tải về và mở lên.

Đang dùng bản cũ hơn 1.4.1 mà không thấy app báo gì: tải lại file ở Bước 1 rồi mở lên. Playlist và bài đã thích vẫn còn nguyên.

### Nếu không cài được

- **Không thấy nút Run anyway:** máy có thể đang bật Smart App Control của Windows 11, tính năng này chặn các app chưa có chữ ký số. Máy đó hiện chưa cài được Dimusiz. Đừng tắt tính năng bảo vệ này chỉ để cài app.
- **Máy của công ty hoặc trường học:** người quản lý máy có thể đã chặn việc cài app lạ. Hãy hỏi họ trước.
- **Lỗi khác:** chụp màn hình rồi gửi ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).

### Gỡ app

Mở **Settings** của Windows, vào **Apps**, tìm Dimusiz trong danh sách rồi chọn **Uninstall**.

## Cần biết trước

- Dimusiz còn mới và chưa được thử trên nhiều máy Windows. Gặp lỗi thì báo ở mục [Issues](https://github.com/nguyenlamduy11-del/dimusiz/issues).
- App cần có mạng để phát nhạc, trừ những bài bạn đã tải về.
- Vài bài app không tự phát được sẽ chuyển sang trình phát của YouTube.
- Khi YouTube thay đổi cách hoạt động, app có thể ngừng phát cho tới khi có bản cập nhật.
- Đây là app không chính thức, không do YouTube, Google hay Spotify làm ra hoặc bảo trợ. Ảnh bìa và tên bài trong ảnh chụp thuộc về chủ sở hữu của chúng.

## Ghi công

Dimusiz dùng các thư viện mã nguồn mở [YouTube.js](https://github.com/LuanRT/YouTube.js) và [BgUtils](https://github.com/LuanRT/BgUtils) của LuanRT, cùng [Electron](https://www.electronjs.org). Lời bài hát lấy từ [LRCLIB](https://lrclib.net) và LyricsPlus. Giấy phép của từng thư viện nằm trong file [THIRD-PARTY.md](THIRD-PARTY.md).

---

<h2 id="english">English</h2>

Dimusiz is a music player for Windows that plays from YouTube Music. No account needed, and your library stays on your computer.

- A side column with the current song, its album, its artist and what comes next
- A queue you can reorder, playlists, liked songs and history
- Lyrics that follow the music, when LRCLIB or LyricsPlus has them
- Downloads for listening without the internet
- A full window player, playback speed, a sleep timer and listening stats
- Import of Spotify playlists and albums, by link or CSV file
- Updates that download and install by themselves

**Install:** open the [latest release](https://github.com/nguyenlamduy11-del/dimusiz/releases/latest), download `Dimusiz-Setup.exe` under Assets and run it (Windows 10 or later, 64 bit). If Windows shows "Windows protected your PC", choose More info, then Run anyway. The app is not code signed yet, so PCs with Smart App Control turned on may block it completely. The app then installs and opens by itself.

Dimusiz is an unofficial player. It is not made or endorsed by YouTube, Google or Spotify.
