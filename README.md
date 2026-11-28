<p align="center">
  <img src="docs/icon.png" width="128" height="128" alt="Biểu tượng Cicada">
</p>

<h1 align="center">Cicada · 知了</h1>

<p align="center">
  Mọi cuộc gọi. Mọi buổi phát trực tiếp. Không còn rào cản ngôn ngữ.<br>
  Hiểu, trả lời và ghi nhớ mọi thứ. Ghi chú cuộc họp theo thời gian thực, bản ghi song ngữ, phụ đề và thông dịch trên Mac, Windows, Linux và Android.
</p>

<p align="center">
  <a href="https://cicada.indaloop.app"><img src="https://img.shields.io/badge/Website-cicada.indaloop.app-E8552B?style=for-the-badge" alt="Trang web: cicada.indaloop.app" height="36"></a>
  &nbsp;
  <a href="https://cicada.indaloop.app/en/download/"><img src="https://img.shields.io/badge/T%E1%BA%A3i-Mac%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20Android-15171C?style=for-the-badge" alt="Tải cho Mac, Windows, Linux và Android" height="36"></a>
  &nbsp;
  <a href="https://github.com/quyen2867"><img src="https://img.shields.io/badge/Follow-@quyen2867-15171C?style=for-the-badge&logo=github&logoColor=white" alt="Theo dõi @quyen2867 trên GitHub" height="36"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14.4%2B-black" alt="macOS 14.4+">
  <img src="https://img.shields.io/badge/Windows-10%202004%2B-black" alt="Windows 10 2004+">
  <img src="https://img.shields.io/badge/Ubuntu-22.04%2B-black" alt="Ubuntu 22.04+">
  <img src="https://img.shields.io/badge/Android-10%2B-black" alt="Android 10+">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0">
</p>

<p align="center">⭐ Đặt Star cho repo nếu bạn thấy hữu ích để tìm lại sau này nhé</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.vi.md">Tiếng Việt</a></p>

> **Được duy trì bởi [@quyen2867](https://github.com/quyen2867)** · Giấy phép Apache-2.0.

> [!WARNING]
> **Lưu ý**: Cicada không liên quan đến bất kỳ loại tiền mã hóa, token hay NFT nào. Chúng tôi chưa từng phát hành đồng coin nào và sẽ không bao giờ làm vậy.

Trong các cuộc họp hoặc buổi phát trực tiếp, Cicada hiển thị phụ đề song ngữ theo thời gian thực và viết ghi chú cuộc họp có cấu trúc ngay khi nghe. Khi đến lượt bạn nói, hãy giữ phím nói (phím `⌥` bên phải trên Mac, phím `Ctrl` bên phải trên Windows, có thể tùy chỉnh) và nói—bên kia sẽ nghe thấy giọng nói đã được dịch ngay trong cuộc gọi. Cicada nghe trực tiếp âm thanh hệ thống mà không cần gửi bot vào cuộc họp, nên không ai nhận ra điều gì. Trên máy Mac dùng chip Apple silicon, toàn bộ nhận diện giọng nói đều chạy ngay trên thiết bị, vì vậy âm thanh không bao giờ rời khỏi máy tính của bạn.

**Hoạt động ở đâu**: Bất cứ thứ gì phát ra âm thanh trên máy tính của bạn—Tencent Meeting, Feishu, DingTalk, WeCom, Zoom, Teams, Google Meet, Webex, Discord và trò chuyện thoại Telegram, cùng với X Spaces, YouTube, Twitch, Bilibili Live, podcast và các trang web. Trên điện thoại, hệ thống chặn ghi âm từ các ứng dụng gọi điện và họp—hãy bật loa ngoài và dùng chế độ **Trực tiếp (In person)** thay thế.

<p align="center">
  <img src="docs/demo.gif" width="800" alt="Một buổi phát trực tiếp tiếng Anh trên YouTube với ghi chú tiếng Trung, chủ đề và sơ đồ xương cá của Cicada bên phải, cùng phụ đề song ngữ ở dưới">
</p>

## Nền tảng

| Nền tảng | Yêu cầu | Ghi chú |
|---|---|---|
| Mac | macOS 14.4+, Apple silicon / Intel | Đầy đủ tính năng. Nhận diện ngay trên thiết bị với Apple silicon (không cần khóa API); Intel cần khóa Ling (giọng nói được nhận diện bởi Ming) |
| Windows | Windows 10 2004+, x64 / ARM64 | Cần khóa dịch vụ AI (Ling, OpenRouter, ZenMux, v.v.); xem [windows/](windows/README.md) |
| Linux | Máy tính để bàn Ubuntu 22.04 / 24.04 | Cần khóa dịch vụ AI; cửa sổ ghi chú sẽ hiện trong khi chia sẻ màn hình; xem [linux/](linux/README.md) |
| Android | Android 10+ | Cần khóa dịch vụ AI; phụ đề cho video và livestream, thông dịch trực tiếp; xem [android/](android/README.md) |

Bộ cài đặt có trên [trang tải](https://cicada.indaloop.app/en/download/) và [Releases](https://github.com/quyen2867/cicada/releases). Cả bốn nền tảng dùng chung một số phiên bản và định dạng bản ghi cuộc họp. Các phần bên dưới dùng ứng dụng Mac để giới thiệu tính năng.

## Tính năng

### Ghi chú trực tiếp và bản ghi song ngữ

Trong khi nghe, Cicada sắp xếp tóm tắt, chủ đề và ý chính, kết luận, việc cần làm, sơ đồ xương cá và bảng thuật ngữ. Nhấn vào bất kỳ kết luận hoặc việc cần làm nào để quay lại ngay dòng gốc. Nhấn `⌘F` để tìm kiếm—ngay cả từ đồng âm bị nhận diện sai cũng hiện ra.

Khi đã kết nối dịch vụ AI, tên và thuật ngữ bị nghe nhầm sẽ được sửa ngay tại chỗ: từ đồng âm được hiệu đính tức thì, còn tên lạ sẽ được hỏi một lần và tự động sửa sau khi bạn xác nhận. Bạn có thể điền sẵn các thuật ngữ thường dùng vào **Word list** trong phần Cài đặt. Sau cuộc họp, chọn **Edit line…** để sửa hàng loạt cùng một từ bị nghe nhầm trong toàn bộ phiên, với hỗ trợ hoàn tác đầy đủ.

### Phụ đề trực tiếp và nhận diện ngôn ngữ

Cicada nhận diện ngôn ngữ đang nói trong vài giây và dịch sang ngôn ngữ hệ thống của bạn; nhấn `⌃⌥S` để đổi chế độ hiển thị. Thanh phụ đề chỉ xuất hiện khi có người nói và trở nên trong suốt khi trỏ chuột vào để không che khuất. Trên macOS 26 với Apple silicon, Cicada còn nghe lại ngay trên máy để tinh chỉnh từng dòng sau 15 đến 30 giây, sửa lỗi chính tả và từ bị sót.

### Cuộc họp trực tiếp và hỗn hợp

Nhấn **Turn on mic** để thu âm người nói trong phòng. Cuộc họp hỗn hợp dùng chung nút này: âm thanh máy tính được ghi nhãn **Online** và âm thanh mic ghi nhãn **In room**, gộp trong một bản ghi duy nhất (trên macOS 14 và 15, bật mic chỉ nghe phòng). Khi dùng loa, Cicada tự loại bỏ âm thanh trùng lặp; khi đeo tai nghe, cả hai bên có thể nói cùng lúc và đều được ghi lại. Windows và Linux áp dụng quy tắc tương tự.

Trên Mac, mũi tên nhỏ bên cạnh nút cho phép chọn mic sử dụng (ví dụ iPhone hoặc mic hội nghị) mà không đổi mic mặc định của hệ thống. Âm thanh mic thu được chỉ đưa vào ghi chú, không bao giờ phát vào cuộc họp; để bên kia nghe được bạn, hãy dùng tính năng thông dịch đồng thời bên dưới.

### Thông dịch đồng thời

Giữ phím `⌥` bên phải và nói để bên kia nghe giọng nói đã dịch của bạn trong ứng dụng họp.

Trên Mac, bạn cũng có thể bật **Hands-free** trong **Settings › Interpreting**: chỉ cần bắt đầu nói trong khi nghe cuộc họp, âm thanh cuộc họp sẽ tự động giảm nhỏ và giọng nói đã dịch của bạn được phát ra sau một khoảng dừng 1 giây. Tính năng này tạm dừng khi mic đang bật, và nên quay lại dùng phím nói khi có người ở gần để giọng của họ không bị nhầm thành của bạn.

Bật thông dịch sẽ chuyển mic hệ thống sang BlackHole 2ch, một trình điều khiển ảo bạn có thể tải và cài đặt chỉ với một nhấn. Với khóa API Ling, bạn có thể dùng giọng tự nhiên hoặc nhân bản giọng của mình từ đoạn thu 8 đến 30 giây; không có khóa thì vẫn dùng được giọng có sẵn của macOS. Thông dịch trên Windows và Linux, chế độ Trực tiếp trên Android cũng có thể dùng giọng của bạn, nhân bản từ đoạn thu 10 đến 15 giây với khóa Ling.

<p align="center">
  <img src="docs/interpreting.png" width="640" alt="Cài đặt thông dịch với phím nói Option phải, ngôn ngữ đích, bản nghe thử giọng Ming và các giọng macOS">
</p>

### Bản ghi cuộc họp

Bản ghi song ngữ, ghi chú và tệp âm thanh gốc được lưu trên thiết bị của bạn. Nhấn vào bất kỳ dòng nào để phát từ vị trí đó, văn bản sẽ được tô sáng và cuộn theo. Mô hình nhận diện giọng nói ngay trên máy tự tách người nói (và điền tên khi có khóa Ling), bạn có thể đổi tên hoặc gộp họ bất cứ lúc nếu nhận diện nhầm. Trên Mac, hãy đặt tên cho người nói và nhấn **Remember this voice** (nên hỏi ý kiến họ trước) để các cuộc họp sau nhận ra họ; dấu giọng nói chỉ lưu trên Mac này, quản lý hoặc xóa trong **Settings › General › Remember speakers**. Hiện tại mục "bạn" trong bản ghi chỉ gồm những gì bạn nói khi giữ phím nói; việc ghi lại trực tiếp lời bạn nói đang nằm trong [lộ trình](#roadmap).

Sau cuộc họp, bạn có thể tạo ghi chú sau, nhấn vào tóm tắt, kết luận hoặc việc cần làm trong cửa sổ chính để sửa ngay tại chỗ, dùng **Transcribe Again** trên bản ghi nếu chọn nhầm ngôn ngữ, xuất sang Markdown, Word và phụ đề SRT, hoặc chuyển văn bản tệp âm thanh/video địa phương qua **File › Import Recording or Video…**. Trên Mac, **Copy Notes** (⇧⌘C) dán vào Feishu, Notion hoặc Word kèm tiêu đề, danh sách và hình sơ đồ xương cá, hoặc dạng Markdown vào khung trò chuyện. Bật **Settings › General › Save to folder** để mỗi cuộc họp cũng tự động lưu thành Markdown (có phần frontmatter ở đầu cho các agent) vào vault Obsidian hoặc thư mục khác, và tự cập nhật khi bạn đổi tên hoặc tạo lại ghi chú.

Nhấn **Share…** để tạo liên kết tới ghi chú (có thể kèm toàn bộ bản ghi song ngữ) với thời hạn và mật khẩu; trước khi tải lên, ứng dụng tự chặn khóa API, thông tin công ty chưa công bố và các nội dung nhạy cảm khác.

<p align="center">
  <img src="docs/records.png" width="640" alt="Cửa sổ bản ghi cuộc họp với người nói được nhận diện và bản ghi song ngữ Anh - Trung từng dòng">
</p>

## Quyền riêng tư & Quyền truy cập

**Mac Apple silicon**: Việc ghi âm và nhận diện giọng nói chạy trên máy của bạn; âm thanh không bao giờ rời đi. Chỉ văn bản đã nhận diện được gửi ra (để dịch và viết ghi chú). Ngoại lệ: các dòng bạn nói khi thông dịch có cấu hình khóa Ling, nhấn **Use Ling for Now**, hoặc chuyển sang dịch vụ tự host trong **Settings › AI Service** sẽ gửi âm thanh tới dịch vụ tương ứng. Không có khóa API, phụ đề trực tiếp, dịch, bản ghi cuộc họp và thông dịch đều miễn phí. Ghi chú trực tiếp, dịch giọng nói một bước và nhân bản giọng nói cần khóa API Ling (dịch vụ LLM của Ant Group) của riêng bạn. Một giờ họp tốn khoảng ¥0,15 đến ¥1 nhân dân tệ, và Ling cấp ¥10 tín dụng miễn phí mỗi tháng, đủ cho 10 đến 50 giờ.

**Mac Intel, Windows, Linux, Android**: Nhận diện giọng nói chạy trên đám mây và cần khóa dịch vụ AI; âm thanh được gửi theo từng đoạn tới Ming của Ling hoặc dịch vụ bạn chọn (OpenRouter, ZenMux, v.v.). Bản ghi âm và bản ghi cuộc họp vẫn chỉ lưu trên thiết bị của bạn.

Ứng dụng Mac chỉ xin quyền khi bạn dùng tính năng tương ứng, và mọi thứ khác vẫn hoạt động bình thường nếu bạn từ chối:

| Quyền | Dùng để | Nếu không cấp |
|---|---|---|
| Ghi âm hệ thống (Screen & System Audio Recording) | Nghe âm thanh hệ thống để tạo phụ đề; không bao giờ ghi màn hình | Phụ đề và ghi chú không hoạt động |
| Microphone | Giữ để nói hoặc dùng **Hands-free** khi thông dịch; nhấn **Turn on mic** để nghe phòng họp | Không thể nói để dịch hoặc nghe phòng |
| Input Monitoring | Nhận diện phím `⌥` bên phải (không chặn hay ghi lại phím khác) | Đổi sang phím tắt `⌃`/`⌘` để bỏ qua quyền này |
| Mật khẩu quản trị | Cài mic ảo BlackHole 2ch (chỉ hỏi một lần) | Bên kia không nghe được thông dịch; các tính năng khác vẫn dùng được |

- **Mạng minh bạch**: Chỉ kết nối internet để dịch (`translate.googleapis.com`), tới dịch vụ AI bạn cấu hình (như `api.ant-ling.com`), tải trình điều khiển BlackHole đã được Apple notarize (đối chiếu SHA-256), và kiểm tra cập nhật GitHub mỗi ngày một lần. Không phân tích, không theo dõi và không có máy chủ riêng.
- **Lưu trữ cục bộ**: Bản ghi và tệp âm thanh nằm trong `~/Library/Application Support/LiveSubs`. Khóa và mẫu giọng của bạn chỉ đọc được bởi tài khoản hệ thống hiện tại và bị loại khỏi Time Machine cùng nhật ký.
- **Ẩn khỏi chụp màn hình**: Trên Mac, chia sẻ màn hình, quay màn hình và chụp ảnh màn hình không thể bắt được cửa sổ ghi chú. Bạn có thể bật thủ công **Show in screen sharing** khi cần quay demo.

## Mô hình

Bảng dưới đây là thiết lập trên máy Mac Apple silicon. Khi dùng dịch vụ tự host (**Other (OpenAI-compatible)**), bạn có thể bật **Send audio and text only to your service** trong **Settings › AI Service** để bỏ hoàn toàn Google.

| Tính năng | Có khóa Ling | Không có khóa / dự phòng |
|---|---|---|
| Nhận diện giọng nói và phát hiện ngôn ngữ | Apple `SpeechAnalyzer` / `SpeechTranscriber` (trên thiết bị); macOS 14.4–15 dùng `SFSpeechRecognizer` (trên thiết bị, cần bật Dictation) | Giống như trên |
| Dịch câu đã nói xong | Ling `Ling-3.1-flash` (đổi sang `Ling-3.0-flash` trong Settings › AI Service) | Google Translate → Apple `Translation` (trên thiết bị, chỉ macOS 26) |
| Dịch câu đang được nói | Google Translate | Hiện bản gốc cho đến khi thay bằng bản dịch toàn câu |
| Ghi chú trực tiếp và bản đầy đủ sau họp | Ling `Ling-3.1-flash` | Không có |
| Kiểm tra khóa có hoạt động không | Ling `Ling-3.0-tiny` (1 token) | — |
| Thông dịch: nghe và dịch | Ming `Ming-3.0-audio-flash` (một bước) | Nhận diện trên thiết bị của Apple + chuỗi dịch ở trên |
| Thông dịch: phát giọng và nhân bản giọng | Ming `Ming-3.0-tts-0.5B` | Giọng có sẵn của Mac (`AVSpeechSynthesizer`), không nhân bản |
| Nhận diện người nói | WeSpeaker ResNet34-LM (đóng gói, chạy trên thiết bị qua Core ML) | Giống như trên |

## Cấu hình khóa API Ling

1. Đăng ký và đăng nhập trên [nền tảng mở Ling](https://chat.ant-ling.com/platform/api), tạo token và sao chép khóa bắt đầu bằng `sk-`.
2. Mở **Settings › AI Service** trong Cicada (hoặc biểu ngữ ở đầu cửa sổ ghi chú), dán khóa và lưu.

**Không đăng ký được Ling?** Ở góc trên bên phải của **Settings › AI Service** (hoặc nhấn **Can't use Ling?** trong khi thiết lập), bạn có thể chuyển sang OpenRouter, ZenMux, OpenAI hoặc bất kỳ dịch vụ tương thích OpenAI nào (kể cả dịch vụ chạy locally hoặc trong LAN như Ollama, vLLM, SGLang, Qwen3-ASR và Whisper).

Sau khi đổi, ghi chú trực tiếp và dịch toàn câu vẫn hoạt động, OpenRouter và ZenMux cũng dùng được giọng Gemini tự nhiên cho thông dịch; dịch giọng một bước và nhân bản giọng chỉ Ling hỗ trợ. Với dịch vụ tự host, ghi chú và đặt tên người nói có thể dùng mô hình mạnh hơn riêng, hoặc kết nối dịch vụ khác (nhập địa chỉ và khóa riêng); tìm mô hình trong danh sách hoặc nhập trực tiếp nếu không có. Khi Windows, Linux hoặc Android đổi sang dịch vụ khác, việc nghe bên kia cũng đi qua dịch vụ mới, nên phụ đề chậm hơn Ling khoảng 1–2 giây. Nếu kết nối thất bại, phần Cài đặt báo trực tiếp đó là lỗi khóa, mô hình hay proxy (xem [trang hướng dẫn](https://cicada.indaloop.app/en/start/#proxy) để biết chi tiết proxy).

## Yêu cầu & Cài đặt

Bộ cài đặt nằm trên [trang Releases](https://github.com/quyen2867/cicada/releases/latest) và [trang web](https://cicada.indaloop.app); bạn đối chiếu checksum SHA-256 với `checksums.txt` trong Releases. Nếu có thắc mắc, hãy mở Issue tại [quyen2867/cicada](https://github.com/quyen2867/cicada/issues).

### Mac

Cần macOS 14.4+ (Apple silicon và Intel). Trên Apple silicon dùng macOS 14.4–15, trước tiên vào **System Settings › Keyboard** để bật **Dictation** và thêm ngôn ngữ cần nhận diện; macOS 26 dùng trực tiếp mô hình mới trên thiết bị, không cần Dictation; máy Intel dùng nhận diện Ming trên đám mây và cần khóa Ling.

Tải `Cicada-<version>-macOS-AppleSilicon.dmg` hoặc `Cicada-<version>-macOS-Intel.dmg` rồi kéo Cicada vào Applications (kiểm tra bằng `shasum -a 256 Cicada-*.dmg`). Ứng dụng được ký và notarize bởi Apple nên mở bằng cách nhấn đúp. Làm theo hướng dẫn ban đầu để cấp quyền và thử cuộc họp mẫu.

<p align="center">
  <img src="docs/onboarding.png" width="640" alt="Bước thiết lập thứ hai phát cuộc họp mẫu hai người với phụ đề song ngữ trực tiếp">
</p>

### Windows

Cần Windows 10 2004+ (x64 hoặc Snapdragon ARM64). Tải bộ cài và nhấn đúp để cài không cần quyền quản trị. Nếu SmartScreen chặn, nhấn **More info › Run anyway**. Khi dùng thông dịch, hướng dẫn sẽ hỗ trợ cài mic ảo VB-Cable miễn phí.

### Linux

Cần máy để bàn Ubuntu 22.04 hoặc 24.04 (x86_64 hoặc arm64). Tải `Cicada-<version>-Linux.tar.gz` rồi chạy `tar xzf Cicada-<version>-Linux.tar.gz && cicada-linux/install.sh` trong terminal. Tính năng thông dịch tự tạo "Cicada Microphone" mà không cần cài driver. Cửa sổ trên Linux không thể ẩn khỏi chia sẻ màn hình, nên cửa sổ ghi chú sẽ báo rằng nó đang hiện khi bạn chia sẻ màn hình. Để bật **Settings › General › Save meeting audio**, trước tiên hãy cài các định dạng phương tiện bên thứ ba của hệ thống (như `ubuntu-restricted-extras`) để có bộ mã AAC. Bật **Settings › Word list › Fix misheard words live** sẽ gửi thêm một yêu cầu văn bản cho mỗi câu.

### Android

Cần Android 10+. Tải và cài `Cicada-<version>-Android.apk`; trên Android 15 trở lên, hãy cho phép cài đặt bị hạn chế trong Thông tin ứng dụng khi bật phụ đề nổi lần đầu. Ứng dụng cũng có nhận diện giọng nói trên thiết bị để tách người nói và sửa từ nghe nhầm ngay khi nghe. Các ứng dụng gọi điện và họp trên Android chặn thu âm nội bộ—hãy bật loa ngoài và chuyển sang chế độ **In person**.

## Lộ trình

Xếp theo thứ tự ưu tiên sơ bộ; bạn thoải mái mở Issue để đề xuất tính năng muốn có. Xem chi tiết tại [docs/ROADMAP.md](docs/ROADMAP.md).

- **Ghi lại lời tôi nói**: Liên tục nghe mic với khử tiếng vang trong cuộc họp để lời bạn nói trực tiếp cũng có trong bản ghi và ghi chú.
- **Ký mã số cho Windows**: Ký chính thức cho bộ cài Windows để bỏ cảnh báo bảo mật (ứng dụng Mac đã được notarize), và đưa khóa AI vào keychain hệ thống.
- **Nhận diện người nói trên các nền tảng khác**: Mac đã nhớ giọng của đồng nghiệp thường gặp và nhận ra họ ở các cuộc họp sau; Windows, Linux và Android sẽ được tiếp theo.
- **Ghi chú không cần khóa**: Tạo ghi chú cuộc họp trên các máy Mac được hỗ trợ bằng mô hình trên thiết bị của Apple.
- **Android lên cửa hàng ứng dụng**: Không còn phải cài APK thủ công.
- **iPhone và iPad**: Bắt đầu với nghe phòng họp, thông dịch trực tiếp và bản ghi cuộc họp.

## Gỡ cài đặt

Thoát Cicada và kéo ứng dụng từ thư mục Applications vào Thùng rác. Bản ghi và tệp âm thanh nằm trong `~/Library/Application Support/LiveSubs`, có thể xóa thủ công nếu không cần nữa. Để xóa cài đặt, chạy:

```bash
defaults delete com.quyen2867.cicada
```

## Phát triển

Ứng dụng Mac chỉ cần Xcode Command Line Tools (`xcode-select --install`) và không có phụ thuộc bên thứ ba. Trên macOS 27, nếu báo thiếu `SwiftUIMacros`, hãy cài Xcode đầy đủ và chạy `sudo xcode-select -s /Applications/Xcode.app`. Để build các nền tảng khác, xem [windows/README.md](windows/README.md), [linux/README.md](linux/README.md) và [android/README.md](android/README.md).

```bash
scripts/build.sh            # build dev → build/Cicada.app ("Cicada Dev", chạy song song với bản release)
open build/Cicada.app
scripts/package.sh          # đóng gói DMG, zip và checksum SHA-256
```

Xem [AGENTS.md](AGENTS.md) để biết kiến trúc mã nguồn. Mã nguồn trang web nằm trong `site/` (tạo bởi `scripts/site.py`), và lịch sử phát hành nằm trong [CHANGELOG.md](CHANGELOG.md) hoặc [trang changelog](https://cicada.indaloop.app/changelog/).

## Giấy phép

Dự án được cấp phép theo [Apache-2.0](LICENSE). Trình điều khiển mic ảo BlackHole 2ch được cấp phép GPL; nó không được đóng gói trong bộ cài mà được tải từ địa chỉ chính thức khi bạn nhấn cài đặt. Mô hình nhận diện giọng đi kèm là [WeSpeaker](https://github.com/wenet-e2e/wespeaker) ResNet34-LM huấn luyện trên VoxCeleb (CC BY 4.0), chuyển sang Core ML bởi `scripts/convert-voiceprint.py`.
