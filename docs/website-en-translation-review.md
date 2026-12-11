# PTHub Website — Bản dịch tiếng Anh để duyệt

**Trạng thái** · WAITING FOR FINAL PM APPROVAL. Chưa được phép triển khai code.

## Bối cảnh và phạm vi

PTHub giúp người tập tìm và kết nối với huấn luyện viên Gym, Yoga, Boxing và các bộ môn khác. Người tập dùng ứng dụng để xem lịch, ghi lại quá trình tập và theo dõi tiến độ. Huấn luyện viên dùng ứng dụng để xây dựng hồ sơ, quản lý học viên, giao buổi tập và theo dõi tiến độ.

Website hiện có ba trang tiếng Việt. Phạm vi dự kiến khi triển khai là tiếng Anh mặc định và công tắc EN / VI trên cả ba trang. Việc triển khai cần phê duyệt riêng. Tài liệu này dùng nội dung trong repo làm bản gốc để đối chiếu và duyệt nội dung hiển thị, metadata, nhãn hỗ trợ tiếp cận và văn bản pháp lý. Sáu ảnh trên trang chủ giữ nguyên, kể cả chữ tiếng Việt trong ảnh. Bản dịch nhãn ảnh chỉ áp dụng cho văn bản thay thế trên website.

Nguồn đối chiếu · [Trang chủ](../index.html) · [Chính sách bảo mật](../privacy/index.html) · [Điều khoản sử dụng](../terms/index.html) · [Nhãn menu động](../assets/js/main.js)

## Thuật ngữ theo ngữ cảnh PTHub

| Tiếng Việt | Tiếng Anh đề xuất | Cách dùng |
| --- | --- | --- |
| Huấn luyện viên / HLV / PT | trainer | Dùng cho nhiều bộ môn. Dùng personal trainer khi bản gốc ghi rõ “huấn luyện viên cá nhân”. |
| Người tập | people who train | Dùng cho người tập nói chung. |
| Học viên / hồ sơ học viên | client / client profile | Dùng cho người hoặc hồ sơ do HLV quản lý. |
| Lịch tập / lịch dạy | training schedule / Trainer Schedule | “Lịch dạy” là lịch làm việc của HLV trong ảnh ứng dụng. |
| Buổi tập / bài tập / chương trình tập | workout session / exercise / training program | Một buổi có thể bao gồm nhiều bài tập. |
| Buổi tập mẫu / nhóm bài tập | workout template / exercise group | Dùng trong mô tả thư viện và tính năng huấn luyện. |
| Nhật ký tập luyện / tiến trình tập luyện | workout log / training progress | Dùng “progress” khi nguồn ghi ngắn gọn là “tiến trình” hoặc “tiến độ”. |
| Gói tập / bảo lưu gói tập | training package / package hold | Dùng cho gói tập mà huấn luyện viên quản lý cho học viên. |
| Gói trả phí / gói dùng thử / quyền lợi subscription | paid plan / trial plan / subscription benefits | Dùng cho gói dịch vụ của PTHub dành cho HLV. |
| Liên kết HLV–học viên | trainer–client link | Dùng “linked” khi nói về việc liên kết trong ứng dụng. |
| Người dùng | user | Viết hoa “User” khi điều khoản định nghĩa và dùng thuật ngữ này như một vai trò. |

## Nội dung dùng chung trên cả ba trang

| Vị trí | Bản hiện tại (VI) | Bản đề xuất (EN) |
| --- | --- | --- |
| Ngôn ngữ tài liệu HTML | vi | en |
| Liên kết bỏ qua điều hướng | Chuyển đến nội dung chính | Skip to main content |
| Nhãn logo dẫn về trang chủ ở header và footer | PTHub — Trang chủ | PTHub — Home |
| Văn bản thay thế của logo ở header và footer | Logo PTHub | PTHub logo |
| Nhãn nút menu khi đóng, trong HTML và JavaScript | Mở menu | Open menu |
| Nhãn nút menu khi mở, trong JavaScript | Đóng menu | Close menu |
| Nhãn vùng điều hướng | Điều hướng chính | Main navigation |
| Header / footer | Dành cho ai | Who It’s For |
| Header / footer | Khám phá ứng dụng | Explore the App |
| Header / footer | Chính sách bảo mật | Privacy Policy |
| Header / footer | Điều khoản sử dụng | Terms of Service |
| Nút tải ứng dụng | Tải ứng dụng | Download the App |
| Nhãn danh sách liên kết tải | Liên kết tải ứng dụng | App download links |
| Cửa hàng ứng dụng | Apple App Store | Apple App Store |
| Cửa hàng ứng dụng | Google Play | Google Play |
| Tiêu đề cột footer | Thông tin | Information |
| Tiêu đề cột footer | Pháp lý & hỗ trợ | Legal & Support |
| Liên kết email hỗ trợ | pthub.vn@gmail.com | pthub.vn@gmail.com |
| Bản quyền ở footer và phần liên hệ pháp lý | © 2026 PTHub. Bản quyền thuộc về PTHub. | © 2026 PTHub. PTHub owns the copyright. |
| Mô tả thương hiệu ở footer hai trang pháp lý | PTHub là nền tảng công nghệ hỗ trợ kết nối người tập và huấn luyện viên cá nhân, đồng thời hỗ trợ quản lý hoạt động huấn luyện. | PTHub is a technology platform that helps people who train connect with personal trainers and supports the management of training activities. |
| Dòng kết ở footer hai trang pháp lý | Kết nối để tập luyện tốt hơn. | Connect and train better. |

## Trang chủ

| Vị trí | Bản hiện tại (VI) | Bản đề xuất (EN) |
| --- | --- | --- |
| Tiêu đề tab | PTHub — Kết nối để tập luyện tốt hơn | PTHub — Connect and Train Better |
| Mô tả trang | PTHub kết nối người tập và huấn luyện viên cá nhân trên một nền tảng thể hình hiện đại. | PTHub connects people who train with personal trainers on a modern fitness platform. |
| Dòng giới thiệu trên tiêu đề chính | PTHUB – HUẤN LUYỆN VIÊN QUANH BẠN | PTHUB — TRAINERS NEAR YOU |
| Tiêu đề chính, dòng 1 | Kết nối với HLV. | Connect with trainers. |
| Tiêu đề chính, dòng 2 | Tập luyện có hệ thống. | Train systematically. |
| Mô tả dưới tiêu đề chính | PTHub giúp bạn tìm kiếm và kết nối với huấn luyện viên Gym, Yoga, Boxing và nhiều bộ môn thể thao khác. Đồng thời hỗ trợ quản lý lịch tập, lưu giữ nhật ký và theo dõi hành trình tập luyện trên một nền tảng. | PTHub helps you find and connect with trainers in gym training, yoga, boxing, and many other sports. It also helps you manage your training schedule, keep a workout log, and track your training journey on one platform. |
| Nút ở khối giới thiệu | Khám phá PTHub | Explore PTHub |
| Dòng giới thiệu nhóm người dùng | PTHub dành cho ai? | Who Is PTHub For? |
| Tiêu đề nhóm người dùng | Một ứng dụng cho PT và người tập. | One app for trainers and people who train. |
| Mô tả nhóm người dùng | Kết nối trực tiếp, quản lý tập luyện tập trung và theo dõi tiến độ rõ ràng. | Connect directly, manage training in one place, and track progress clearly. |
| Nhãn thẻ người tập | 01 / NGƯỜI TẬP | 01 / PEOPLE WHO TRAIN |
| Tiêu đề thẻ người tập | Tìm HLV phù hợp với bạn. | Find the right trainer for you. |
| Tính năng người tập 1 | Khám phá hồ sơ huấn luyện viên Gym, Yoga, Boxing và các bộ môn khác. | Explore trainer profiles for gym training, yoga, boxing, and other disciplines. |
| Tính năng người tập 2 | Kết nối trực tiếp, nhận lịch tập, theo dõi chỉ số cơ thể và lưu giữ lịch sử tập luyện qua từng giai đoạn. | Connect directly, receive your training schedule, track body metrics, and keep a training history through each stage. |
| Nhãn thẻ huấn luyện viên | 02 / HUẤN LUYỆN VIÊN | 02 / TRAINERS |
| Tiêu đề thẻ huấn luyện viên | Quản lý học viên chuyên nghiệp. | Manage your clients professionally. |
| Tính năng huấn luyện viên | Dù bạn là PT Gym, HLV Yoga, Boxing hay huấn luyện các bộ môn khác, PTHub hỗ trợ xây dựng hồ sơ, quản lý học viên, sắp xếp lịch tập, giao buổi tập và theo dõi tiến độ. | Whether you are a gym personal trainer, a yoga or boxing trainer, or coach another discipline, PTHub helps you build a profile, manage clients, arrange training schedules, assign workout sessions, and track progress. |
| Dòng giới thiệu mục ứng dụng | Khám phá ứng dụng | Explore the App |
| Tiêu đề mục ứng dụng | Kết nối, quản lý và theo dõi tập luyện. | Connect, manage, and track your training. |
| Mô tả mục ứng dụng | Từ tìm kiếm huấn luyện viên đến quản lý lịch tập, nhật ký và tiến độ, PTHub giúp người tập và HLV theo dõi hoạt động huấn luyện tập trung trên một nền tảng. | From finding trainers to managing training schedules, workout logs, and progress, PTHub helps people who train and trainers track coaching activities in one place. |
| Tính năng 01 | Tìm kiếm và kết nối HLV | Find and connect with trainers |
| Tính năng 02 | Lịch tập và buổi tập | Training schedules and workout sessions |
| Tính năng 03 | Nhật ký và tiến độ tập luyện | Workout logs and training progress |
| Tính năng 04 | Quản lý học viên và gói tập | Client and training package management |
| Mô tả thương hiệu ở footer | PTHub – Huấn luyện viên quanh bạn. Kết nối người tập với huấn luyện viên Gym, Yoga, Boxing và nhiều bộ môn thể thao khác, đồng thời hỗ trợ quản lý và theo dõi hành trình tập luyện. | PTHub — Trainers near you. PTHub connects people who train with trainers in gym training, yoga, boxing, and many other sports, and also helps manage and track the training journey. |
| Dòng kết ở footer | Tập luyện có dữ liệu. Quản lý có hệ thống. | Train with data. Manage systematically. |

### Nhãn ảnh và vùng ảnh trên trang chủ

| Vị trí | Bản hiện tại (VI) | Bản đề xuất (EN) |
| --- | --- | --- |
| Ảnh banner | PTHub kết nối người tập với huấn luyện viên quanh bạn | PTHub connects people who train with trainers near you |
| Ảnh thẻ người tập | Màn hình PTHub dành cho người tập tìm kiếm huấn luyện viên | PTHub screen for people who train to find trainers |
| Ảnh thẻ huấn luyện viên | Màn hình PTHub dành cho huấn luyện viên quản lý học viên | PTHub screen for trainers to manage their clients |
| Nhãn vùng ảnh | Các vị trí dành cho ảnh chụp màn hình ứng dụng | Spaces for app screenshots |
| Ảnh app-discover.jpeg | Màn hình khám phá huấn luyện viên trên PTHub | Trainer discovery screen on PTHub |
| Ảnh app-trainer-profile.jpeg | Màn hình hồ sơ và tiến trình tập luyện trên PTHub | Profile and training progress screen on PTHub |
| Ảnh app-training-management.jpeg | Màn hình quản lý buổi tập trên PTHub | Workout session management screen on PTHub |

Sai lệch giữa alt text gốc và ảnh được ghi ở mục [Alt text gốc lệch với ảnh](#alt-text-gốc-lệch-với-ảnh).

## Tiêu đề, metadata và mục lục pháp lý

| Vị trí | Bản hiện tại (VI) | Bản đề xuất (EN) |
| --- | --- | --- |
| Privacy · Tiêu đề tab | Chính sách bảo mật — PTHub | Privacy Policy — PTHub |
| Privacy · Mô tả trang | Chính sách bảo mật và chính sách xóa tài khoản, dữ liệu của PTHub. | PTHub’s Privacy Policy and Account and Data Deletion Policy. |
| Terms · Tiêu đề tab | Điều khoản sử dụng — PTHub | Terms of Service — PTHub |
| Terms · Mô tả trang | Điều khoản sử dụng dịch vụ PTHub và các điều khoản bổ sung cho Store, bên thứ ba. | PTHub’s Terms of Service and supplemental terms for app stores and third parties. |
| Cả hai · Dòng trên tiêu đề | PTHub / Thông tin pháp lý | PTHub / Legal Information |
| Privacy · Tiêu đề trang và liên kết mục lục | Chính sách bảo mật | Privacy Policy |
| Privacy · Dòng giới thiệu | Cách PTHub thu thập, sử dụng, bảo vệ dữ liệu và quy trình xóa tài khoản, dữ liệu của người dùng. | How PTHub collects, uses, and protects data, and the process for deleting users’ accounts and data. |
| Privacy · Nhãn hỗ trợ tiếp cận của mục lục | Mục lục chính sách | Policy table of contents |
| Privacy · Liên kết mục lục | Xóa tài khoản & dữ liệu | Account & Data Deletion |
| Terms · Tiêu đề trang và liên kết mục lục | Điều khoản sử dụng | Terms of Service |
| Terms · Dòng giới thiệu | Điều khoản sử dụng dịch vụ và điều khoản bổ sung áp dụng cho Store cùng các dịch vụ bên thứ ba. | Terms of Service and supplemental terms that apply to app stores and third-party services. |
| Terms · Nhãn hỗ trợ tiếp cận của mục lục | Mục lục điều khoản | Terms table of contents |
| Terms · Liên kết mục lục | Store & bên thứ ba | App Stores & Third Parties |
| Cả hai · Tiêu đề mục lục | Trong trang này | On This Page |
| Cả hai · Liên kết mục lục | Liên hệ | Contact |
| Cả hai · Ngày cập nhật | Cập nhật lần cuối: 06/06/2026. | Last updated June 6, 2026. |
| Privacy · Phụ đề phần B | (Privacy Policy) | (Privacy Policy) |
| Terms · Phụ đề phần A | (Terms of Service) | (Terms of Service) |

### Lời mở đầu dùng chung trên hai trang pháp lý

| Bản hiện tại (VI) | Bản đề xuất (EN) |
| --- | --- |
| Tài liệu này bao gồm Điều khoản sử dụng dịch vụ, Điều khoản gói trả phí, Chính sách bảo mật và Chính sách xóa tài khoản/dữ liệu của ứng dụng PTHub. | This document includes the Terms of Service, Paid Plan Terms, Privacy Policy, and Account and Data Deletion Policy for the PTHub app. |
| Bằng việc tải xuống, đăng ký, truy cập hoặc sử dụng PTHub, bạn xác nhận rằng bạn đã đọc, hiểu và đồng ý với các nội dung dưới đây. Nếu bạn không đồng ý, vui lòng không sử dụng ứng dụng. | By downloading, signing up for, accessing, or using PTHub, you confirm that you have read, understood, and agreed to the provisions below. If you do not agree, please do not use the app. |

## Điều khoản sử dụng và điều khoản bổ sung

### PART A — TERMS OF SERVICE

*Bản gốc (VI) · PHẦN A - ĐIỀU KHOẢN SỬ DỤNG DỊCH VỤ*

#### 1. Definitions

<details>
<summary>Bản gốc (VI) · 1. Định nghĩa</summary>

Trong tài liệu này:

- “PTHub”, “Ứng dụng”, “Nền tảng” là ứng dụng di động PTHub và các hệ thống kỹ thuật liên quan do chúng tôi vận hành.
- “Người dùng” là cá nhân đăng ký, truy cập hoặc sử dụng PTHub.
- “Huấn luyện viên” hoặc “HLV” là Người dùng đăng ký hoặc được phê duyệt sử dụng chế độ Huấn luyện viên.
- “Học viên” là Người dùng hoặc hồ sơ học viên được HLV quản lý trong ứng dụng.
- “Hồ sơ học viên” là hồ sơ dùng để lưu thông tin tập luyện, lịch tập, tiến trình, gói tập và dữ liệu liên quan của học viên.
- “Gói trả phí” là các gói dịch vụ dành cho HLV được cung cấp qua Apple App Store, Google Play hoặc các cơ chế hỗ trợ hợp lệ khác do PTHub cho phép.
- “Nội dung người dùng” là thông tin, bài đăng, tin nhắn, ảnh, ghi chú, lịch tập, tiến trình, phản hồi hoặc dữ liệu khác do Người dùng tạo, tải lên hoặc nhập vào PTHub.

</details>

The following definitions apply in this document.

- “PTHub,” “App,” and “Platform” mean the PTHub mobile app and the related technical systems we operate.
- “User” means an individual who signs up for, accesses, or uses PTHub.
- “Trainer” or “HLV” means a User who registers or is approved to use Trainer Mode.
- “Client” means a User or a Client Profile that a Trainer manages in the App.
- “Client Profile” means a profile used to store a Client’s training information, training schedules, progress, training packages, and related data.
- “Paid Plan” means a service plan for Trainers offered through the Apple App Store, Google Play, or other valid support mechanisms permitted by PTHub.
- “User Content” means information, posts, messages, images, notes, training schedules, progress records, feedback, or other data that Users create, upload, or enter in PTHub.

#### 2. Description of the Service

<details>
<summary>Bản gốc (VI) · 2. Mô tả dịch vụ</summary>

PTHub là nền tảng công nghệ hỗ trợ kết nối, quản lý và vận hành hoạt động huấn luyện giữa HLV và học viên.

Các chức năng có thể bao gồm:

- Đăng ký và quản lý tài khoản Người dùng.
- Đăng ký, chỉnh sửa và quản lý hồ sơ HLV.
- Tìm kiếm, xem thông tin, lưu yêu thích và liên hệ HLV.
- Nhắn tin giữa Người dùng và HLV.
- Tạo và quản lý hồ sơ học viên.
- Liên kết HLV với học viên thông qua mã QR, lời mời hoặc quy trình liên kết trong ứng dụng.
- Tạo, giao, chỉnh sửa và theo dõi lịch tập, buổi tập, bài tập và chương trình tập.
- Ghi nhận tiến trình tập luyện, cân nặng, ảnh tiến trình, timeline và ghi chú.
- Quản lý gói tập, trạng thái học viên, bảo lưu hoặc hết hạn.
- Cung cấp thư viện bài tập, buổi tập mẫu, nhóm bài tập và nội dung hỗ trợ tập luyện.
- Gửi thông báo, nhắc lịch, thông báo hệ thống và thông báo liên quan đến gói dịch vụ.
- Cung cấp gói dùng thử, gói trả phí, quyền lợi subscription và các chức năng quản trị liên quan.
- Tiếp nhận báo cáo người dùng, phản hồi, yêu cầu hỗ trợ và xử lý vi phạm.

Một số chức năng có thể chỉ khả dụng cho HLV, học viên đã liên kết, tài khoản có gói phù hợp hoặc tài khoản được phê duyệt.

</details>

PTHub is a technology platform that helps Trainers and Clients connect and helps manage and run coaching activities between them.

Features may include the following.

- Signing up for and managing User accounts.
- Registering, editing, and managing Trainer profiles.
- Searching for Trainers, viewing their information, saving them as favorites, and contacting them.
- Messaging between Users and Trainers.
- Creating and managing Client Profiles.
- Linking Trainers and Clients through QR codes, invitations, or the in-app linking process.
- Creating, assigning, editing, and tracking training schedules, workout sessions, exercises, and training programs.
- Recording training progress, body weight, progress photos, timelines, and notes.
- Managing training packages, Client status, and package holds or expiration.
- Providing an exercise library, workout templates, exercise groups, and materials that support training.
- Sending notifications, schedule reminders, system notifications, and service plan notifications.
- Offering trial plans, Paid Plans, subscription benefits, and related administrative features.
- Receiving reports about users, feedback, and support requests, and handling violations.

Some features may only be available to Trainers, linked Clients, accounts on an eligible plan, or approved accounts.

#### 3. PTHub’s Role

<details>
<summary>Bản gốc (VI) · 3. Vai trò của PTHub</summary>

PTHub là nền tảng công nghệ hỗ trợ quản lý và kết nối. Trừ khi được nêu rõ bằng văn bản, PTHub không trực tiếp cung cấp dịch vụ huấn luyện cá nhân, dịch vụ y tế, dịch vụ dinh dưỡng, điều trị, phục hồi chức năng hoặc tư vấn sức khỏe chuyên môn.

PTHub không phải là người sử dụng lao động, đại diện, đối tác, bên bảo lãnh hoặc bên chịu trách nhiệm thay cho HLV hoặc học viên.

Mọi thỏa thuận huấn luyện, lịch tập thực tế, chi phí ngoài ứng dụng, kết quả tập luyện, tranh chấp cá nhân hoặc rủi ro phát sinh giữa HLV và học viên thuộc trách nhiệm của các bên liên quan, trừ trường hợp pháp luật có quy định khác.

</details>

PTHub is a technology platform that supports management and connections. Unless expressly stated in writing, PTHub does not directly provide personal training, medical services, nutrition services, treatment, rehabilitation, or professional health advice.

PTHub is not an employer, representative, partner, guarantor, or a party responsible on behalf of Trainers or Clients.

Unless otherwise provided by law, the parties involved are responsible for all coaching arrangements, actual training schedules, off-app costs, training results, personal disputes, and risks arising between Trainers and Clients.

#### 4. Conditions for Using an Account

<details>
<summary>Bản gốc (VI) · 4. Điều kiện sử dụng tài khoản</summary>

Bạn cam kết:

- Cung cấp thông tin chính xác, đầy đủ và cập nhật.
- Bảo mật thông tin đăng nhập và thiết bị của mình.
- Không cho người khác sử dụng tài khoản của bạn.
- Chịu trách nhiệm đối với mọi hoạt động phát sinh từ tài khoản của mình.
- Không sử dụng PTHub cho mục đích bất hợp pháp, gian lận, quấy rối, xâm phạm quyền riêng tư hoặc gây hại cho người khác.

Ứng dụng không dành cho người dưới 16 tuổi. Người dùng từ đủ 16 tuổi đến dưới 18 tuổi cần có sự đồng ý của cha mẹ hoặc người giám hộ hợp pháp khi sử dụng ứng dụng.

</details>

You commit to the following.

- Provide accurate, complete, and up-to-date information.
- Keep your sign-in information and devices secure.
- Do not let others use your account.
- Take responsibility for all activity on your account.
- Do not use PTHub for illegal purposes, fraud, harassment, invasion of privacy, or harm to others.

The App is not intended for anyone under 16. Users who are at least 16 but under 18 need consent from a parent or legal guardian to use the App.

#### 5. Trainer Accounts

<details>
<summary>Bản gốc (VI) · 5. Tài khoản Huấn luyện viên</summary>

Khi đăng ký hoặc sử dụng chế độ HLV, bạn hiểu và đồng ý rằng:

- Bạn chịu trách nhiệm về tính chính xác của thông tin hồ sơ, hình ảnh, mô tả kinh nghiệm, dịch vụ và nội dung bạn cung cấp.
- Bạn chỉ được sử dụng hồ sơ HLV, bài đăng và công cụ quản lý học viên cho mục đích phù hợp với hoạt động huấn luyện, chăm sóc học viên và vận hành dịch vụ hợp pháp.
- Bạn không được mạo danh, cung cấp thông tin sai lệch, sử dụng chứng chỉ/bằng cấp không thuộc về mình hoặc gây hiểu nhầm về năng lực chuyên môn.
- Bạn chịu trách nhiệm đối với nội dung lịch tập, hướng dẫn, ghi chú, bài tập, phản hồi và kế hoạch huấn luyện mà bạn tạo hoặc giao cho học viên.
- Bạn phải tôn trọng quyền riêng tư, dữ liệu cá nhân và thông tin sức khỏe/tập luyện của học viên.

PTHub có thể phê duyệt, từ chối, tạm ẩn, khóa hoặc chấm dứt quyền HLV nếu phát hiện vi phạm, thông tin không phù hợp, hành vi gây hại, lạm dụng hoặc theo yêu cầu pháp luật.

Việc phê duyệt hoặc hiển thị hồ sơ HLV trên PTHub không đồng nghĩa với việc PTHub xác nhận bằng cấp, chứng chỉ, kinh nghiệm, năng lực chuyên môn hoặc bảo đảm kết quả huấn luyện của HLV. Người dùng và học viên cần tự đánh giá, cân nhắc và trao đổi rõ trước khi tham gia bất kỳ hoạt động huấn luyện nào.

</details>

When you sign up for or use Trainer Mode, you understand and agree to the following.

- You are responsible for the accuracy of your profile information, images, descriptions of experience, services, and content you provide.
- You may use your Trainer profile, posts, and client management tools only for purposes consistent with coaching, supporting Clients, and operating lawful services.
- You must not impersonate anyone, provide inaccurate or misleading information, use certificates or degrees that do not belong to you, or give a misleading impression of your professional abilities.
- You are responsible for the content of training schedules, instructions, notes, exercises, feedback, and coaching plans that you create or assign to Clients.
- You must respect Clients’ privacy, personal data, and health and training information.

PTHub may approve or deny Trainer permissions, temporarily hide Trainer profiles from public view, or lock or terminate Trainer permissions if it detects violations, inappropriate information, harmful conduct, or abuse, or if required by law.

Approval or display of a Trainer profile on PTHub does not mean that PTHub verifies the Trainer’s degrees, certificates, experience, or professional abilities, or guarantees the Trainer’s coaching results. Users and Clients need to make their own assessment, consider the matter, and communicate clearly before taking part in any coaching activity.

#### 6. Client Profiles and Client Management

<details>
<summary>Bản gốc (VI) · 6. Hồ sơ học viên và quản lý học viên</summary>

PTHub cho phép HLV tạo hoặc quản lý hồ sơ học viên theo các quyền được cấp trong ứng dụng.

Bạn hiểu rằng:

- Hồ sơ học viên là trung tâm lưu trữ thông tin tập luyện, lịch tập, gói tập, tiến trình và dữ liệu liên quan.
- Một HLV chỉ được truy cập/chỉnh sửa dữ liệu học viên trong phạm vi quan hệ quản lý hợp lệ và quyền hiện có.
- Một học viên hoặc chủ hồ sơ có thể xem dữ liệu của mình theo chức năng ứng dụng hỗ trợ.
- Khi quan hệ quản lý kết thúc, một số dữ liệu lịch sử có thể được giữ lại để đảm bảo tính toàn vẹn của lịch sử tập luyện, tiến trình, báo cáo, audit, hỗ trợ hoặc nghĩa vụ pháp lý.
- HLV không được sử dụng dữ liệu học viên ngoài mục đích huấn luyện, hỗ trợ học viên hoặc mục đích đã được học viên đồng ý.

</details>

PTHub allows Trainers to create or manage Client Profiles according to the permissions granted in the App.

You understand the following.

- A Client Profile is the central place for storing training information, training schedules, training packages, progress, and related data.
- A Trainer may access or edit Client data only within the scope of a valid client management relationship and existing permissions.
- A Client or profile owner can view their data through the features the App supports.
- When the client management relationship ends, some historical data may be retained to preserve the integrity of training history and progress, and for reporting, audits, support, or legal obligations.
- Trainers must not use Client data for any purpose other than coaching, supporting the Client, or a purpose the Client has agreed to.

#### 7. Training Schedules, Exercises, Progress, and Coaching Content

<details>
<summary>Bản gốc (VI) · 7. Lịch tập, bài tập, tiến trình và nội dung huấn luyện</summary>

PTHub có thể cho phép HLV hoặc Người dùng tạo, chỉnh sửa, giao, xem hoặc theo dõi:

- Lịch tập.
- Buổi tập.
- Bài tập.
- Buổi tập mẫu.
- Gói tập.
- Cân nặng.
- Ảnh tiến trình.
- Timeline tiến trình.
- Ghi chú và dữ liệu tập luyện khác.

Bạn hiểu rằng nội dung này chỉ có tính hỗ trợ quản lý và tham khảo. PTHub không bảo đảm rằng mọi bài tập, lịch tập hoặc hướng dẫn là phù hợp với thể trạng, bệnh lý, giới hạn vận động, mục tiêu hoặc điều kiện sức khỏe của từng cá nhân.

HLV chịu trách nhiệm về nội dung huấn luyện do mình tạo/giao. Học viên và Người dùng chịu trách nhiệm lắng nghe cơ thể, dừng tập khi có dấu hiệu bất thường và tham khảo ý kiến chuyên gia y tế khi cần.

</details>

PTHub may allow Trainers or Users to create, edit, assign, view, or track the following.

- Training schedules.
- Workout sessions.
- Exercises.
- Workout templates.
- Training packages.
- Body weight.
- Progress photos.
- Progress timelines.
- Notes and other training data.

You understand that this content only supports management and serves as a reference. PTHub does not guarantee that every exercise, training schedule, or instruction is suitable for each individual’s physical condition, medical conditions, mobility limitations, goals, or state of health.

Trainers are responsible for the coaching content they create or assign. Clients and Users are responsible for listening to their bodies, stopping training if they notice any unusual signs, and consulting a healthcare professional when needed.

#### 8. Health Disclaimer

<details>
<summary>Bản gốc (VI) · 8. Tuyên bố miễn trừ về sức khỏe</summary>

PTHub không cung cấp tư vấn y tế, chẩn đoán, điều trị, phục hồi chức năng hoặc lời khuyên thay thế bác sĩ/chuyên gia y tế.

Trước khi bắt đầu bất kỳ chương trình tập luyện nào, đặc biệt nếu bạn có bệnh lý nền, chấn thương, đang mang thai, đang dùng thuốc hoặc có dấu hiệu sức khỏe bất thường, bạn nên tham khảo ý kiến bác sĩ hoặc chuyên gia có thẩm quyền.

Bạn tự chịu trách nhiệm về quyết định tập luyện, cường độ tập luyện và mọi rủi ro liên quan đến sức khỏe, chấn thương hoặc tổn thất phát sinh từ việc sử dụng thông tin, lịch tập, bài tập hoặc hướng dẫn trong PTHub.

</details>

PTHub does not provide medical advice, diagnosis, treatment, rehabilitation, or guidance that substitutes for advice from a physician or other healthcare professional.

Before starting any training program, you should consult a physician or qualified professional, especially if you have an underlying medical condition or injury, are pregnant, are taking medication, or notice any unusual signs related to your health.

You are personally responsible for your decision to train, your training intensity, and any health risks, injuries, or losses arising from using information, training schedules, exercises, or instructions in PTHub.

#### 9. Messaging, Chat, and User Interactions

<details>
<summary>Bản gốc (VI) · 9. Tin nhắn, chat và tương tác giữa người dùng</summary>

PTHub có thể cung cấp tính năng nhắn tin giữa Người dùng và HLV thông qua dịch vụ bên thứ ba.

Bạn không được sử dụng tính năng chat hoặc tương tác trong ứng dụng để:

- Quấy rối, đe dọa, xúc phạm, kỳ thị hoặc làm hại người khác.
- Gửi spam, quảng cáo không liên quan hoặc nội dung lừa đảo.
- Gửi nội dung khiêu dâm, bạo lực, bất hợp pháp hoặc xâm phạm quyền người khác.
- Thu thập, yêu cầu hoặc phát tán thông tin cá nhân nhạy cảm trái phép.
- Mạo danh người khác hoặc gây hiểu nhầm về danh tính.
- Giao dịch, dụ dỗ hoặc thực hiện hành vi vi phạm pháp luật.

PTHub có quyền xử lý tài khoản, nội dung, báo cáo hoặc bằng chứng liên quan khi phát hiện vi phạm hoặc nhận được báo cáo hợp lệ.

</details>

PTHub may provide messaging between Users and Trainers through third-party services.

You must not use chat or in-app interactions for any of the following.

- Harassing, threatening, insulting, discriminating against, or harming others.
- Sending spam, unrelated advertising, or fraudulent content.
- Sending pornographic, violent, or illegal content, or content that infringes on others’ rights.
- Unlawfully collecting, requesting, or distributing sensitive personal information.
- Impersonating others or misrepresenting your identity.
- Conducting unlawful transactions, unlawfully enticing others, or otherwise engaging in unlawful conduct.

PTHub has the right to take action regarding accounts, content, reports, or related evidence if it detects a violation or receives a valid report.

#### 10. Reports, Feedback, and Handling Violations

<details>
<summary>Bản gốc (VI) · 10. Báo cáo, phản hồi và xử lý vi phạm</summary>

Người dùng có thể gửi báo cáo người dùng, phản hồi hoặc yêu cầu hỗ trợ thông qua ứng dụng.

PTHub có thể xem xét nội dung báo cáo, bằng chứng đính kèm, metadata liên quan, lịch sử xử lý và thông tin tài khoản cần thiết để:

- Đánh giá vi phạm.
- Bảo vệ người dùng.
- Ngăn chặn lạm dụng, spam, lừa đảo hoặc hành vi gây hại.
- Hỗ trợ kỹ thuật và vận hành dịch vụ.
- Thực hiện nghĩa vụ pháp lý hoặc yêu cầu từ cơ quan có thẩm quyền.

Báo cáo sai sự thật, báo cáo ác ý hoặc lạm dụng tính năng báo cáo có thể dẫn đến hạn chế chức năng, khóa tài khoản hoặc các biện pháp xử lý khác.

</details>

Users can submit reports about users, provide feedback, or request support through the App.

PTHub may review the content of the report, attached evidence, related metadata, handling history, and necessary account information for the following purposes.

- Assess violations.
- Protect users.
- Prevent abuse, spam, fraud, or harmful conduct.
- Provide technical support and operate the service.
- Comply with legal obligations or requests from competent authorities.

False or malicious reports or misuse of the reporting feature may lead to feature restrictions, account locks, or other action.

#### 11. User Content

<details>
<summary>Bản gốc (VI) · 11. Nội dung người dùng</summary>

Bạn giữ quyền sở hữu đối với nội dung hợp pháp do bạn tạo hoặc tải lên PTHub. Tuy nhiên, bạn cấp cho PTHub quyền sử dụng, lưu trữ, sao lưu, hiển thị, xử lý, truyền tải và phân phối nội dung đó trong phạm vi cần thiết để vận hành, bảo mật, hỗ trợ và cải thiện dịch vụ.

Bạn cam kết không đăng tải hoặc nhập vào PTHub nội dung:

- Vi phạm pháp luật.
- Xâm phạm quyền riêng tư, danh dự, uy tín, hình ảnh hoặc tài sản trí tuệ của người khác.
- Gây hại, lừa đảo, sai lệch, thù ghét, khiêu dâm, bạo lực hoặc không phù hợp với mục đích của ứng dụng.
- Chứa mã độc, spam hoặc nội dung gây ảnh hưởng đến hệ thống.

PTHub có thể gỡ bỏ, ẩn, hạn chế hoặc xử lý nội dung vi phạm mà không cần thông báo trước trong trường hợp cần thiết.

</details>

You retain ownership of lawful content you create or upload to PTHub. However, you grant PTHub the right to use, store, back up, display, process, transmit, and distribute that content to the extent needed to operate, secure, support, and improve the service.

You undertake not to post or enter content in PTHub that does any of the following.

- Violates the law.
- Infringes on others’ privacy, honor, reputation, image, or intellectual property.
- Is harmful, fraudulent, inaccurate, hateful, pornographic, violent, or inconsistent with the purpose of the App.
- Contains malicious code, spam, or content that affects the system.

PTHub may remove, hide, restrict, or otherwise take action on violating content without prior notice when necessary.

#### 12. Trial Plans, Paid Plans, and Subscription Benefits

<details>
<summary>Bản gốc (VI) · 12. Gói dùng thử, gói trả phí và quyền lợi subscription</summary>

PTHub có thể cung cấp gói dùng thử và các gói trả phí cho HLV, bao gồm nhưng không giới hạn ở Basic, Pro và Scale.

Quyền lợi của từng gói có thể bao gồm:

- Số lượng học viên có thể quản lý.
- Quyền tạo/quản lý lịch tập, buổi tập, bài tập, gói tập hoặc tính năng nâng cao.
- Quyền truy cập các công cụ quản lý HLV.
- Các quyền lợi khác được hiển thị trong ứng dụng tại từng thời điểm.

PTHub có thể thay đổi tính năng, giới hạn, tên gói hoặc quyền lợi trong phạm vi pháp luật cho phép và sẽ cố gắng thông báo khi thay đổi ảnh hưởng đáng kể đến người dùng.

Khi subscription hết hạn, bị hủy, bị thu hồi hoặc không còn đủ điều kiện, một số chức năng của HLV có thể chuyển sang chế độ chỉ đọc hoặc bị giới hạn. Dữ liệu hiện có có thể vẫn được giữ lại theo chính sách dữ liệu và để đảm bảo tính toàn vẹn lịch sử.

</details>

PTHub may offer trial plans and Paid Plans for Trainers, including but not limited to Basic, Pro, and Scale.

The benefits of each plan may include the following.

- The number of Clients that can be managed.
- The right to create or manage training schedules, workout sessions, exercises, or training packages, or to use advanced features.
- Access to trainer management tools.
- Other benefits shown in the App from time to time.

PTHub may change features, limits, plan names, or benefits to the extent permitted by law and will make efforts to notify Users of changes that materially affect them.

When a subscription expires, is canceled, is revoked, or is no longer eligible, some Trainer features may become read-only or limited. Existing data may still be retained in accordance with the data policy and to preserve the integrity of historical data.

#### 13. Payments Through the Apple App Store and Google Play

<details>
<summary>Bản gốc (VI) · 13. Thanh toán qua Apple App Store và Google Play</summary>

Các gói trả phí trong ứng dụng có thể được thanh toán thông qua Apple App Store hoặc Google Play tùy nền tảng thiết bị.

Khi mua gói qua Apple hoặc Google:

- Thanh toán được xử lý bởi Apple hoặc Google.
- Gói có thể tự động gia hạn theo chu kỳ cho đến khi bạn hủy theo quy trình của Apple hoặc Google.
- Việc hủy gói, quản lý phương thức thanh toán, yêu cầu hoàn tiền hoặc tranh chấp thanh toán có thể phải thực hiện thông qua tài khoản Apple hoặc Google của bạn.
- Sau khi hủy tự động gia hạn, bạn thường vẫn có thể sử dụng quyền lợi đã trả tiền cho đến hết thời gian gói hiện tại, trừ trường hợp hoàn tiền, thu hồi hoặc chính sách của Apple/Google quy định khác.
- PTHub không kiểm soát toàn bộ quy trình thanh toán, phê duyệt, hoàn tiền hoặc chính sách xử lý giao dịch của Apple/Google.

Bạn có trách nhiệm kiểm tra kỹ thông tin gói, giá, chu kỳ gia hạn và điều kiện trước khi xác nhận mua.

</details>

Paid Plans in the App may be paid for through the Apple App Store or Google Play, depending on the device platform.

When you buy a plan through Apple or Google, the following applies.

- Apple or Google processes the payment.
- The plan may renew automatically according to its cycle until you cancel through Apple’s or Google’s process.
- You may have to use your Apple or Google account to cancel the plan, manage your payment method, request a refund, or handle a payment dispute.
- After canceling automatic renewal, you can generally still use the benefits you paid for until the current plan period ends, except in cases of a refund or revocation, or where Apple or Google policy provides otherwise.
- PTHub does not control every part of Apple’s or Google’s payment, approval, or refund process, or their transaction processing policies.

You are responsible for carefully reviewing the plan details, price, renewal cycle, and terms before confirming your purchase.

#### 14. Refunds, Plan Cancellations, and Payment Status

<details>
<summary>Bản gốc (VI) · 14. Hoàn tiền, hủy gói và trạng thái thanh toán</summary>

Việc hủy gói hoặc yêu cầu hoàn tiền đối với giao dịch qua Apple App Store hoặc Google Play phải tuân theo chính sách và quy trình của Apple hoặc Google.

PTHub có thể nhận thông báo từ Apple/Google về các trạng thái như:

- Gia hạn thành công.
- Hủy tự động gia hạn.
- Lỗi thanh toán.
- Thời gian gia hạn thanh toán.
- Hết hạn.
- Hoàn tiền.
- Thu hồi giao dịch.
- Trạng thái cần xem xét thủ công.

PTHub sẽ cập nhật quyền lợi trong ứng dụng dựa trên thông tin nhận được từ Apple/Google và hệ thống nội bộ. Trong một số trường hợp, việc cập nhật quyền lợi có thể bị trễ do hệ thống store, mạng, webhook, xác minh giao dịch hoặc lỗi kỹ thuật.

Nếu bạn cho rằng quyền lợi gói của mình không được cập nhật đúng, vui lòng liên hệ hỗ trợ và cung cấp thông tin cần thiết như tài khoản, nền tảng mua, thời điểm mua và hóa đơn/biên nhận nếu có.

</details>

Canceling a plan or requesting a refund for an Apple App Store or Google Play transaction must follow Apple’s or Google’s policies and procedures.

PTHub may receive notifications from Apple or Google about statuses such as the following.

- Successful renewal.
- Automatic renewal turned off.
- Payment failure.
- Payment grace period.
- Expiration.
- Refund.
- Transaction revocation.
- Manual review required.

PTHub will update in-app benefits based on information received from Apple or Google and internal systems. In some cases, benefit updates may be delayed due to store systems, the network, webhooks, transaction verification, or technical errors.

If you believe your plan benefits have not been updated correctly, please contact support with the necessary information, such as your account, purchase platform, purchase time, and invoice or receipt, if available.

#### 15. Manual Granting of Access by Administrators

<details>
<summary>Bản gốc (VI) · 15. Cấp quyền thủ công bởi Admin</summary>

Trong một số trường hợp hỗ trợ, PTHub có thể cấp, gia hạn, vô hiệu hóa hoặc điều chỉnh quyền truy cập gói theo cách thủ công, ví dụ:

- Hỗ trợ lỗi kỹ thuật.
- Khắc phục sự cố thanh toán/xác minh.
- Bồi thường thời gian sử dụng.
- Kiểm thử nội bộ.
- Trường hợp vận hành hợp lệ khác.

Việc cấp quyền thủ công không phải là giao dịch mua qua Apple hoặc Google, không tự động tạo thanh toán, không bảo đảm hoàn tiền và có thể được ghi nhận trong hệ thống audit nội bộ. PTHub có quyền từ chối hoặc thu hồi quyền thủ công nếu phát hiện nhầm lẫn, lạm dụng hoặc vi phạm.

</details>

In some support situations, PTHub may manually grant, extend, disable, or adjust plan access. Examples include the following.

- Assistance with technical errors.
- Resolving payment or verification issues.
- Compensation for usage time.
- Internal testing.
- Other legitimate operational situations.

Manually granted access is not a purchase through Apple or Google, does not automatically generate a payment, and does not guarantee a refund. It may be recorded in the internal audit system. PTHub has the right to deny or revoke manually granted access if it detects an error, abuse, or a violation.

#### 16. Off-App Transactions Between Trainers and Clients

<details>
<summary>Bản gốc (VI) · 16. Giao dịch ngoài ứng dụng giữa HLV và học viên</summary>

PTHub không đứng ra làm trung gian thanh toán cho các thỏa thuận riêng giữa HLV và học viên, trừ khi một tính năng thanh toán cụ thể được PTHub công bố rõ trong ứng dụng.

Mọi khoản phí huấn luyện, thỏa thuận ngoài ứng dụng, hoàn tiền, hủy buổi, tranh chấp dịch vụ giữa HLV và học viên là trách nhiệm của các bên liên quan.

PTHub không chịu trách nhiệm đối với giao dịch ngoài ứng dụng giữa HLV và học viên, trừ trường hợp pháp luật có quy định khác.

</details>

PTHub does not act as a payment intermediary for private agreements between Trainers and Clients unless PTHub expressly announces a specific payment feature in the App.

The parties involved are responsible for any training fees, off-app agreements, refunds, session cancellations, and disputes over services between Trainers and Clients.

PTHub is not responsible for off-app transactions between Trainers and Clients unless otherwise provided by law.

#### 17. Right to Suspend, Lock, or Terminate Accounts

<details>
<summary>Bản gốc (VI) · 17. Quyền tạm ngưng, khóa hoặc chấm dứt tài khoản</summary>

PTHub có thể tạm ngưng, giới hạn, khóa hoặc chấm dứt tài khoản nếu phát hiện hoặc có căn cứ hợp lý cho rằng bạn:

- Vi phạm Điều khoản hoặc Chính sách.
- Cung cấp thông tin sai lệch.
- Lạm dụng tính năng chat, report, feedback, subscription hoặc quản lý học viên.
- Xâm phạm quyền riêng tư, dữ liệu hoặc quyền lợi của người khác.
- Thực hiện hành vi gian lận, spam, lừa đảo, phá hoại hoặc gây rủi ro cho hệ thống.
- Vi phạm pháp luật hoặc yêu cầu từ cơ quan có thẩm quyền.

Trong trường hợp nghiêm trọng, PTHub có thể xử lý mà không cần thông báo trước để bảo vệ người dùng và hệ thống.

</details>

PTHub may suspend, restrict, lock, or terminate an account if it finds or has reasonable grounds to believe that you have done any of the following.

- Violated the Terms or Policy.
- Provided inaccurate or misleading information.
- Misused chat, reporting, feedback, subscription, or client management features.
- Infringed on others’ privacy, data, or interests.
- Engaged in fraud, spam, scams, sabotage, or conduct that poses a risk to the system.
- Violated the law or a requirement imposed by a competent authority.

In serious cases, PTHub may act without prior notice to protect users and the system.

#### 18. Limitation of Liability

<details>
<summary>Bản gốc (VI) · 18. Giới hạn trách nhiệm</summary>

PTHub được cung cấp trên cơ sở “nguyên trạng” và “tùy khả dụng”.

Trong phạm vi pháp luật cho phép, PTHub không chịu trách nhiệm đối với:

- Hành vi, nội dung, năng lực hoặc dịch vụ của HLV/người dùng.
- Chấn thương, thiệt hại sức khỏe hoặc tổn thất phát sinh từ việc tập luyện.
- Tranh chấp giữa HLV và học viên.
- Giao dịch ngoài ứng dụng.
- Gián đoạn hệ thống, lỗi mạng, lỗi thiết bị, lỗi bên thứ ba hoặc mất dữ liệu ngoài kiểm soát hợp lý.
- Quyết định của Apple, Google hoặc bên thứ ba liên quan đến thanh toán, hoàn tiền, khóa tài khoản hoặc xử lý giao dịch.

Không nội dung nào trong tài liệu này loại trừ trách nhiệm không thể loại trừ theo pháp luật áp dụng.

</details>

PTHub is provided on an “as is” and “as available” basis.

To the extent permitted by law, PTHub is not liable for the following.

- The conduct, content, abilities, or services of Trainers or Users.
- Injury, harm to health, or loss arising from training.
- Disputes between Trainers and Clients.
- Off-app transactions.
- System disruptions, network errors, device errors, third-party errors, or data loss beyond PTHub’s reasonable control.
- Decisions by Apple, Google, or third parties regarding payments, refunds, account locks, or transaction processing.

Nothing in this document excludes liability that cannot be excluded under applicable law.

#### 19. Changes to the Service and Terms

<details>
<summary>Bản gốc (VI) · 19. Thay đổi dịch vụ và điều khoản</summary>

PTHub có thể cập nhật ứng dụng, tính năng, gói dịch vụ, Điều khoản hoặc Chính sách theo thời gian.

Nếu thay đổi quan trọng ảnh hưởng đến quyền lợi của bạn, PTHub sẽ cố gắng thông báo trong ứng dụng hoặc bằng phương thức phù hợp. Việc tiếp tục sử dụng PTHub sau khi thay đổi có hiệu lực đồng nghĩa với việc bạn chấp nhận nội dung đã cập nhật.

</details>

PTHub may update the App, features, service plans, Terms, or Policy from time to time.

If an important change affects your rights or benefits, PTHub will try to notify you in the App or by an appropriate means. Continuing to use PTHub after the change takes effect means you accept the updated content.

#### 20. Governing Law and Dispute Resolution

<details>
<summary>Bản gốc (VI) · 20. Luật áp dụng và giải quyết tranh chấp</summary>

Điều khoản này được điều chỉnh bởi pháp luật Việt Nam, trừ trường hợp pháp luật bắt buộc quy định khác.

Mọi tranh chấp sẽ được ưu tiên giải quyết thông qua thương lượng thiện chí. Nếu không đạt được thỏa thuận, tranh chấp sẽ được giải quyết tại cơ quan có thẩm quyền theo quy định pháp luật Việt Nam.

</details>

These Terms are governed by the laws of Vietnam, except where mandatory law requires otherwise.

Priority will be given to resolving all disputes through good-faith negotiations. If no agreement is reached, the dispute will be resolved by a competent authority as provided under Vietnamese law.

### PART D — SUPPLEMENTAL TERMS FOR APP STORES AND THIRD PARTIES

*Bản gốc (VI) · PHẦN D - ĐIỀU KHOẢN BỔ SUNG CHO STORE VÀ BÊN THỨ BA*

#### 1. Apple App Store

<details>
<summary>Bản gốc (VI) · 1. Apple App Store</summary>

Nếu bạn sử dụng PTHub trên thiết bị iOS hoặc mua gói qua Apple App Store, bạn đồng ý rằng:

- Apple có thể xử lý thanh toán, gia hạn, hủy và hoàn tiền theo chính sách của Apple.
- PTHub có thể nhận thông báo từ Apple để cập nhật quyền lợi subscription.
- Bạn cần quản lý subscription Apple trong tài khoản Apple ID/App Store của mình.
- Một số nội dung có thể chịu sự điều chỉnh của điều khoản Apple Media Services hoặc chính sách liên quan của Apple.

</details>

If you use PTHub on an iOS device or buy a plan through the Apple App Store, you agree to the following.

- Apple may handle payments, renewals, cancellations, and refunds under Apple’s policies.
- PTHub may receive notifications from Apple to update subscription benefits.
- You need to manage your Apple subscription in your Apple ID or App Store account.
- Some matters may be governed by the Apple Media Services terms or related Apple policies.

#### 2. Google Play

<details>
<summary>Bản gốc (VI) · 2. Google Play</summary>

Nếu bạn sử dụng PTHub trên Android hoặc mua gói qua Google Play, bạn đồng ý rằng:

- Google có thể xử lý thanh toán, gia hạn, hủy và hoàn tiền theo chính sách của Google Play.
- PTHub có thể nhận Google Real-time Developer Notifications để cập nhật quyền lợi subscription.
- Bạn cần quản lý subscription Google Play trong tài khoản Google Play của mình.
- Một số nội dung có thể chịu sự điều chỉnh của Điều khoản Google Play hoặc chính sách liên quan của Google.

</details>

If you use PTHub on Android or buy a plan through Google Play, you agree to the following.

- Google may handle payments, renewals, cancellations, and refunds under Google Play’s policies.
- PTHub may receive Google Real-time Developer Notifications to update subscription benefits.
- You need to manage your Google Play subscription in your Google Play account.
- Some matters may be governed by the Google Play Terms or related Google policies.

#### 3. Third-Party Services

<details>
<summary>Bản gốc (VI) · 3. Dịch vụ bên thứ ba</summary>

PTHub có thể sử dụng dịch vụ bên thứ ba để cung cấp hạ tầng, chat, thông báo, xác thực, lưu trữ, phân tích lỗi, thanh toán hoặc các chức năng khác. Việc sử dụng các dịch vụ này có thể chịu sự điều chỉnh của chính sách riêng của bên thứ ba đó.

PTHub không chịu trách nhiệm đối với lỗi, gián đoạn, thay đổi chính sách hoặc sự cố nằm ngoài kiểm soát hợp lý của PTHub do bên thứ ba gây ra, trừ trường hợp pháp luật có quy định khác.

</details>

PTHub may use third-party services to provide infrastructure, chat, notifications, authentication, storage, error analysis, payments, or other features. Use of these services may be subject to the third party’s own policies.

PTHub is not liable for errors, disruptions, policy changes, or incidents caused by a third party that are beyond PTHub’s reasonable control, unless otherwise provided by law.

### PART E — CONTACT

*Bản gốc (VI) · PHẦN E - LIÊN HỆ*

#### Contact

<details>
<summary>Bản gốc (VI) · Liên hệ</summary>

Nếu bạn có câu hỏi, phản hồi hoặc yêu cầu liên quan đến Điều khoản, Chính sách bảo mật, subscription hoặc dữ liệu cá nhân, vui lòng liên hệ:

Email: [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

© 2026 PTHub. Bản quyền thuộc về PTHub.

</details>

If you have questions, feedback, or requests about the Terms, Privacy Policy, subscriptions, or personal data, please contact us.

Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

© 2026 PTHub. PTHub owns the copyright.

## Chính sách bảo mật và xóa tài khoản

### PART B — PRIVACY POLICY

*Bản gốc (VI) · PHẦN B - CHÍNH SÁCH BẢO MẬT*

#### 1. Data We Collect

<details>
<summary>Bản gốc (VI) · 1. Dữ liệu chúng tôi thu thập</summary>

PTHub có thể thu thập và xử lý các nhóm dữ liệu sau:

**1.1. Dữ liệu tài khoản**

- Họ tên, tên hiển thị, ảnh đại diện.
- Email, số điện thoại nếu được cung cấp.
- Thông tin đăng nhập/xác thực từ Google, Apple hoặc phương thức đăng nhập khác.
- Vai trò tài khoản, trạng thái tài khoản, session, thiết bị đăng nhập.
- Mã định danh người dùng, mã QR hoặc mã liên kết nội bộ.

**1.2. Dữ liệu hồ sơ HLV**

- Thông tin hồ sơ HLV.
- Mô tả dịch vụ, chuyên môn, kinh nghiệm, khu vực hoạt động.
- Ảnh, bài đăng, timeline, thông tin liên hệ công khai nếu bạn cung cấp.
- Trạng thái phê duyệt, trạng thái hiển thị, trạng thái vi phạm nếu có.

**1.3. Dữ liệu học viên và tập luyện**

- Hồ sơ học viên.
- Quan hệ HLV - học viên.
- Lịch tập, buổi tập, bài tập, chương trình tập.
- Gói tập, trạng thái gói, ngày bắt đầu/kết thúc/bảo lưu/hết hạn.
- Cân nặng, chiều cao, số đo cơ thể, mục tiêu tập luyện, tiến trình, ảnh tiến trình, timeline, ghi chú.
- Dữ liệu được HLV hoặc học viên nhập trong quá trình sử dụng.

Các dữ liệu liên quan đến sức khỏe, thể trạng, số đo cơ thể, ảnh tiến trình và mục tiêu tập luyện có thể được xem là dữ liệu cá nhân nhạy cảm. PTHub chỉ xử lý các dữ liệu này để cung cấp, bảo mật, hỗ trợ và cải thiện chức năng huấn luyện/quản lý học viên trong ứng dụng; không bán, không dùng cho quảng cáo hành vi hoặc mục đích marketing không liên quan.

**1.4. Dữ liệu subscription và thanh toán**

PTHub có thể lưu dữ liệu cần thiết để xác minh và vận hành gói trả phí, bao gồm:

- Gói hiện tại, trạng thái gói, ngày bắt đầu/kết thúc.
- Trạng thái dùng thử, trạng thái trả phí, trạng thái hủy/gia hạn/hết hạn.
- Mã sản phẩm Apple/Google.
- Mã giao dịch hoặc thông tin định danh giao dịch ở dạng cần thiết cho xác minh.
- Trạng thái webhook, thông báo thanh toán, log xử lý giao dịch.
- Dữ liệu hỗ trợ vận hành Payment Ops và xử lý lỗi.

PTHub không lưu trữ đầy đủ thông tin thẻ thanh toán của bạn. Việc thanh toán qua Apple/Google được xử lý bởi Apple/Google theo chính sách của họ.

**1.5. Dữ liệu chat, report và feedback**

- Tin nhắn và metadata cần thiết để cung cấp tính năng chat.
- Báo cáo người dùng, lý do báo cáo, mô tả, ảnh bằng chứng nếu có.
- Phản hồi, yêu cầu hỗ trợ và lịch sử xử lý.
- Thông tin cần thiết để điều tra vi phạm, bảo vệ người dùng và vận hành dịch vụ.

**1.6. Dữ liệu thiết bị, hoạt động và kỹ thuật**

- Loại thiết bị, hệ điều hành, phiên bản ứng dụng.
- FCM/push token.
- Log đăng nhập, session, lỗi kỹ thuật.
- Dữ liệu sử dụng tính năng, sự kiện hệ thống, thông tin bảo mật.
- Địa chỉ IP hoặc thông tin kỹ thuật tương tự nếu cần cho bảo mật và vận hành.

</details>

PTHub may collect and process the following categories of data.

**1.1. Account data**

- Full name, display name, and profile picture.
- Email address, phone number if provided.
- Sign-in or authentication information from Google, Apple, or another sign-in method.
- Account role, account status, sessions, and devices used to sign in.
- User IDs, QR codes, or internal linking codes.

**1.2. Trainer profile data**

- Trainer profile information.
- Service descriptions, areas of expertise, experience, and service areas.
- Photos, posts, and timelines, as well as public contact information if you provide it.
- Approval status, visibility status, and any violation status.

**1.3. Client and training data**

- Client profiles.
- Trainer–client relationships.
- Training schedules, workout sessions, exercises, and training programs.
- Training packages, package status, and start, end, hold, and expiration dates.
- Weight, height, body measurements, training goals, progress, progress photos, timelines, and notes.
- Data entered by trainers or clients while using the app.

Data related to health, physical condition, body measurements, progress photos, and training goals may be considered sensitive personal data. PTHub processes this data only to provide, secure, support, and improve the app’s training and client management features. PTHub does not sell it or use it for behavioral advertising or unrelated marketing.

**1.4. Subscription and payment data**

PTHub may store the data needed to verify and operate paid plans, including the following.

- Current plan, plan status, and start and end dates.
- Trial status, paid status, and cancellation, renewal, or expiration status.
- Apple/Google product IDs.
- Transaction IDs or identifying transaction information in the form needed for verification.
- Webhook status, payment notifications, and transaction processing logs.
- Data that supports Payment Ops and troubleshooting.

PTHub does not store your full payment card details. Payments made through Apple/Google are processed by Apple/Google under their policies.

**1.5. Chat, report, and feedback data**

- Messages and metadata needed to provide chat.
- Reports about users, reasons for reporting, descriptions, and photos submitted as evidence, if any.
- Feedback, support requests, and records of how they were handled.
- Information needed to investigate violations, protect users, and operate the service.

**1.6. Device, activity, and technical data**

- Device type, operating system, and app version.
- FCM/push tokens.
- Sign-in logs, sessions, and technical errors.
- Feature usage data, system events, and security information.
- IP addresses or similar technical information when needed for security and operations.

#### 2. How We Use Data

<details>
<summary>Bản gốc (VI) · 2. Mục đích sử dụng dữ liệu</summary>

Chúng tôi sử dụng dữ liệu để:

- Tạo và quản lý tài khoản.
- Xác thực đăng nhập, bảo mật session và chống lạm dụng.
- Cung cấp chức năng HLV, học viên, lịch tập, tiến trình, chat và thông báo.
- Xác minh gói trả phí, dùng thử, quyền lợi subscription và trạng thái thanh toán.
- Hỗ trợ người dùng, xử lý report/feedback và giải quyết sự cố.
- Gửi thông báo liên quan đến lịch tập, gói dịch vụ, tài khoản, hệ thống và an toàn.
- Cải thiện hiệu năng, độ ổn định, bảo mật và trải nghiệm sản phẩm.
- Tuân thủ nghĩa vụ pháp lý, yêu cầu hợp lệ từ cơ quan có thẩm quyền hoặc bảo vệ quyền lợi hợp pháp của PTHub/người dùng.

</details>

We use data for the following purposes.

- Create and manage accounts.
- Authenticate sign-ins, secure sessions, and prevent abuse.
- Provide trainer, client, training schedule, progress, chat, and notification features.
- Verify paid plans, trials, subscription benefits, and payment status.
- Support users, handle reports and feedback, and resolve issues.
- Send notifications about training schedules, service plans, accounts, the system, and safety.
- Improve product performance, stability, security, and user experience.
- Comply with legal obligations or valid requests from competent authorities, or protect the lawful interests of PTHub or its users.

#### 3. Sharing Data With Third Parties

<details>
<summary>Bản gốc (VI) · 3. Chia sẻ dữ liệu với bên thứ ba</summary>

PTHub có thể chia sẻ hoặc xử lý dữ liệu thông qua các bên thứ ba cần thiết để vận hành dịch vụ, bao gồm:

- Firebase/Google cho xác thực, thông báo, hạ tầng hoặc dịch vụ kỹ thuật.
- Apple và Google cho xác minh giao dịch, subscription, webhook và thanh toán trong ứng dụng.
- Dịch vụ chat bên thứ ba như Ermis để cung cấp tính năng nhắn tin.
- Dịch vụ lưu trữ, phân phối media hoặc hạ tầng máy chủ.
- Dịch vụ giám sát lỗi, log hệ thống hoặc bảo mật nếu có.
- Cơ quan nhà nước có thẩm quyền khi có yêu cầu hợp pháp.

PTHub không bán dữ liệu cá nhân hoặc dữ liệu cá nhân nhạy cảm của người dùng. Việc chia sẻ dữ liệu, nếu có, chỉ được thực hiện trong phạm vi cần thiết để vận hành dịch vụ, cung cấp chức năng người dùng yêu cầu, bảo vệ an toàn hệ thống, tuân thủ nghĩa vụ pháp lý hoặc các mục đích được nêu trong Chính sách này.

Tin nhắn trong ứng dụng có thể được xử lý bởi dịch vụ chat bên thứ ba để cung cấp chức năng nhắn tin. PTHub không chủ động giám sát mọi nội dung tin nhắn, nhưng có thể xử lý dữ liệu cần thiết khi có báo cáo vi phạm, yêu cầu hỗ trợ, nghĩa vụ pháp lý hoặc lý do an toàn hệ thống.

</details>

PTHub may share or process data through third parties needed to operate the service, including the following.

- Firebase/Google for authentication, notifications, infrastructure, or technical services.
- Apple and Google for transaction verification, subscriptions, webhooks, and in-app payments.
- Third-party chat services such as Ermis to provide messaging.
- Storage, media delivery, or server infrastructure services.
- Error monitoring, system logging, or security services, if used.
- Competent government authorities in response to lawful requests.

PTHub does not sell users’ personal data or sensitive personal data. Where data is shared, sharing is limited to what is necessary to operate the service, provide requested features, protect system security, comply with legal obligations, or fulfill the purposes described in this Policy.

A third-party chat service may process in-app messages to provide messaging. PTHub does not proactively monitor all message content, but may process necessary data when there is a violation report, a support request, a legal obligation, or a reason related to system safety.

#### 4. Who Can See Your Data

<details>
<summary>Bản gốc (VI) · 4. Ai có thể xem dữ liệu của bạn</summary>

Tùy chức năng và quyền truy cập:

- Bạn có thể xem và chỉnh sửa dữ liệu tài khoản của mình.
- HLV có thể xem/quản lý dữ liệu học viên trong phạm vi quan hệ quản lý hợp lệ.
- Học viên/chủ hồ sơ có thể xem dữ liệu của mình theo chức năng ứng dụng hỗ trợ.
- Admin PTHub có thể truy cập dữ liệu cần thiết để vận hành, hỗ trợ, kiểm duyệt, xử lý vi phạm, xử lý subscription/payment và bảo mật.
- Một số thông tin hồ sơ HLV hoặc nội dung công khai có thể được người dùng khác nhìn thấy trong ứng dụng.

</details>

Access depends on the feature and access permissions.

- You can view and edit your own account data.
- Trainers can view or manage client data within the scope of a valid client management relationship.
- Clients or profile owners can view their data through the features the app supports.
- PTHub administrators can access the data needed for operations, support, moderation, handling violations, subscription and payment processing, and security.
- Other users may be able to see certain trainer profile information or public content in the app.

#### 5. Data Storage and Security

<details>
<summary>Bản gốc (VI) · 5. Lưu trữ và bảo mật dữ liệu</summary>

PTHub áp dụng các biện pháp kỹ thuật và tổ chức hợp lý để bảo vệ dữ liệu, bao gồm kiểm soát truy cập, xác thực, phân quyền, log vận hành và các biện pháp bảo mật phù hợp.

Tuy nhiên, không có hệ thống điện tử nào an toàn tuyệt đối. Bạn cần tự bảo vệ tài khoản, thiết bị và thông tin đăng nhập của mình.

Dữ liệu có thể được lưu trữ hoặc xử lý trên máy chủ, dịch vụ cloud hoặc nhà cung cấp hạ tầng đặt tại Việt Nam hoặc ngoài lãnh thổ Việt Nam, tùy theo hạ tầng kỹ thuật được sử dụng.

</details>

PTHub uses reasonable technical and organizational measures to protect data, including access controls, authentication, permission management, operational logs, and appropriate security measures.

No electronic system is completely secure, however. You need to protect your own account, device, and sign-in information.

Data may be stored or processed on servers or through cloud services or infrastructure providers in or outside Vietnam, depending on the technical infrastructure used.

#### 6. Data Retention

<details>
<summary>Bản gốc (VI) · 6. Thời gian lưu trữ dữ liệu</summary>

PTHub lưu trữ dữ liệu trong thời gian cần thiết để:

- Cung cấp dịch vụ.
- Duy trì tài khoản và lịch sử sử dụng.
- Đảm bảo tính toàn vẹn của dữ liệu học viên, lịch tập, tiến trình và subscription.
- Xử lý tranh chấp, báo cáo, hỗ trợ kỹ thuật, audit và nghĩa vụ pháp lý.
- Ngăn chặn gian lận, lạm dụng hoặc vi phạm.

Dữ liệu tài khoản thường được lưu trong thời gian tài khoản còn tồn tại hoặc cho đến khi yêu cầu xóa hợp lệ được xử lý. Một số dữ liệu như log bảo mật, audit, báo cáo vi phạm, feedback, lịch sử subscription/thanh toán, dữ liệu tranh chấp hoặc dữ liệu cần cho nghĩa vụ pháp lý có thể được giữ lại lâu hơn trong phạm vi cần thiết.

Dữ liệu sao lưu kỹ thuật có thể tồn tại trong một thời gian hợp lý trước khi bị ghi đè hoặc xóa theo chu kỳ vận hành. Một số dữ liệu có thể được xóa, ẩn, ẩn danh, tách khỏi tài khoản hoặc giữ lại dưới dạng log/audit theo yêu cầu vận hành và pháp luật.

</details>

PTHub keeps data for as long as needed to do the following.

- Provide the service.
- Maintain accounts and usage history.
- Preserve the integrity of client data, training schedules, progress, and subscriptions.
- Handle disputes, reports, technical support, audits, and legal obligations.
- Prevent fraud, abuse, or violations.

Account data is generally kept while the account exists or until a valid deletion request is processed. Some data may be kept for longer to the extent necessary, including security logs, audit records, violation reports, feedback, subscription and payment history, dispute records, or data needed to comply with legal obligations.

Technical backups may remain for a reasonable period before being overwritten or deleted during routine operations. Some data may be deleted, hidden, anonymized, detached from the account, or retained in logs or audit records in line with operational and legal requirements.

#### 7. User Rights

<details>
<summary>Bản gốc (VI) · 7. Quyền của người dùng</summary>

Trong phạm vi pháp luật và chức năng ứng dụng hỗ trợ, bạn có thể:

- Truy cập và chỉnh sửa một số dữ liệu cá nhân.
- Cập nhật hồ sơ tài khoản hoặc hồ sơ HLV.
- Xóa tài khoản trực tiếp trong ứng dụng.
- Ngừng sử dụng ứng dụng để rút lại sự đồng ý xử lý dữ liệu trong tương lai.
- Liên hệ PTHub để yêu cầu hỗ trợ về dữ liệu, tài khoản hoặc quyền riêng tư.

Một số yêu cầu có thể bị giới hạn nếu dữ liệu cần được giữ lại để tuân thủ pháp luật, bảo vệ quyền lợi hợp pháp, xử lý tranh chấp, chống gian lận, bảo mật, audit hoặc duy trì tính toàn vẹn của dữ liệu hệ thống.

</details>

To the extent permitted by law and supported by the app, you can do the following.

- Access and edit certain personal data.
- Update your account profile or trainer profile.
- Delete your account directly in the app.
- Stop using the app to withdraw consent for future data processing.
- Contact PTHub for help with data, account, or privacy matters.

Some requests may be limited if data needs to be retained to comply with the law, protect lawful interests, resolve disputes, prevent fraud, maintain security, support audits, or preserve the integrity of system data.

#### 8. Children’s Data

<details>
<summary>Bản gốc (VI) · 8. Dữ liệu trẻ em</summary>

PTHub không dành cho người dưới 16 tuổi và không cố ý thu thập dữ liệu từ người dưới 16 tuổi.

Nếu bạn cho rằng trẻ em dưới 16 tuổi đã cung cấp dữ liệu cho PTHub, vui lòng liên hệ để chúng tôi xem xét và xử lý phù hợp.

</details>

PTHub is not intended for anyone under 16 and does not intentionally collect data from anyone under 16.

If you believe a child under 16 has provided data to PTHub, please contact us so we can review the matter and take appropriate action.

#### 9. Push Notifications

<details>
<summary>Bản gốc (VI) · 9. Thông báo đẩy</summary>

PTHub có thể gửi thông báo đẩy liên quan đến:

- Lịch tập, nhắc lịch hoặc workout.
- Tin nhắn hoặc liên hệ.
- Trạng thái gói dịch vụ/subscription.
- Báo cáo, phản hồi, hệ thống hoặc bảo mật.
- Các thông tin vận hành quan trọng khác.

Bạn có thể tắt thông báo trong cài đặt thiết bị, nhưng một số thông báo hệ thống quan trọng vẫn có thể được gửi trong phạm vi kỹ thuật/nền tảng cho phép.

</details>

PTHub may send push notifications about the following.

- Training schedules, schedule reminders, or workouts.
- Messages or contact.
- Service plan or subscription status.
- Reports, feedback, the system, or security.
- Other important operational information.

You can turn off notifications in your device settings. Some important system notifications may still be sent where the technology or platform permits.

#### 10. Privacy Contact

<details>
<summary>Bản gốc (VI) · 10. Liên hệ về quyền riêng tư</summary>

Nếu bạn có câu hỏi về Điều khoản hoặc Chính sách này, vui lòng liên hệ:

Email: [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

</details>

If you have questions about the Terms or this Policy, please contact us.

Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

### PART C — ACCOUNT AND DATA DELETION POLICY

*Bản gốc (VI) · PHẦN C - CHÍNH SÁCH XÓA TÀI KHOẢN VÀ DỮ LIỆU*

#### 1. How to Delete Your Account

<details>
<summary>Bản gốc (VI) · 1. Cách xóa tài khoản</summary>

Người dùng có thể tự xóa tài khoản trực tiếp trong ứng dụng theo quy trình:

Tab Tôi → Cài đặt tài khoản → Thông tin tài khoản → Xóa tài khoản → Chờ thời gian xác nhận → Xác nhận xóa

Ứng dụng có thể yêu cầu bạn xác nhận lại để tránh xóa nhầm.

PTHub ưu tiên cơ chế xóa tài khoản trực tiếp trong ứng dụng để xác thực đúng chủ tài khoản và giảm rủi ro xóa nhầm. Trong trường hợp bạn không thể truy cập tài khoản, đã gỡ ứng dụng hoặc không thể sử dụng luồng xóa trong ứng dụng, bạn có thể liên hệ email hỗ trợ để yêu cầu xóa tài khoản/dữ liệu. PTHub có thể yêu cầu thông tin xác minh bổ sung trước khi xử lý.

</details>

Users can delete their own accounts directly in the app by following these steps.

**Me** tab → **Account settings** → **Account information** → **Delete account** → Wait for the confirmation period to elapse → Confirm deletion

The app may ask you to confirm again to prevent accidental deletion.

PTHub prioritizes in-app account deletion to verify the actual account owner and reduce the risk of accidental deletion. If you cannot access your account, have uninstalled the app, or cannot use the in-app deletion process, you can email support to request deletion of your account or data. PTHub may ask for additional verification information before processing the request.

#### 2. What Happens When You Delete Your Account

<details>
<summary>Bản gốc (VI) · 2. Hệ quả khi xóa tài khoản</summary>

Khi bạn xác nhận xóa tài khoản:

- Tài khoản người dùng có thể bị xóa hoặc vô hiệu hóa khỏi hệ thống đăng nhập.
- Session đăng nhập có thể bị thu hồi.
- Một số dữ liệu cá nhân liên quan có thể bị xóa, ẩn, tách liên kết hoặc ẩn danh.
- Hồ sơ HLV, liên kết HLV-học viên, lời mời, thông báo, token thiết bị và dữ liệu liên quan có thể được xử lý theo logic hệ thống.
- Bạn có thể mất quyền truy cập vào subscription, dữ liệu lịch sử, chat, hồ sơ, lịch tập và các tính năng liên quan.

</details>

When you confirm account deletion, the following may happen.

- The user account may be deleted from or disabled in the sign-in system.
- Sign-in sessions may be revoked.
- Some associated personal data may be deleted, hidden, unlinked, or anonymized.
- Trainer profiles, trainer–client links, invitations, notifications, device tokens, and related data may be processed according to system logic.
- You may lose access to subscriptions, historical data, chats, profiles, training schedules, and related features.

#### 3. Data That May Be Retained

<details>
<summary>Bản gốc (VI) · 3. Dữ liệu có thể được giữ lại</summary>

Một số dữ liệu có thể được giữ lại nếu cần thiết cho:

- Lịch sử tập luyện, tiến trình, workout hoặc dữ liệu học viên đã phát sinh.
- Dữ liệu thuộc về học viên/HLV khác hoặc quan hệ quản lý đã tồn tại.
- Báo cáo vi phạm, feedback, xử lý tranh chấp hoặc an toàn người dùng.
- Lịch sử giao dịch, subscription, hóa đơn, audit log hoặc nghĩa vụ kế toán/pháp lý.
- Bảo mật hệ thống, chống gian lận, chống lạm dụng hoặc tuân thủ yêu cầu pháp luật.
- Sao lưu kỹ thuật trong thời gian hợp lý trước khi bị ghi đè/xóa theo chu kỳ.

PTHub sẽ cố gắng giới hạn dữ liệu giữ lại ở mức cần thiết và xử lý theo chính sách bảo mật.

</details>

Some data may be retained if necessary for the following.

- Training history, progress, workouts, or client data that has already been generated.
- Data belonging to other clients or trainers, or associated with client management relationships that are active or have ended.
- Violation reports, feedback, dispute handling, or user safety.
- Transaction and subscription history, invoices, audit logs, or accounting or legal obligations.
- System security, fraud prevention, abuse prevention, or compliance with legal requirements.
- Technical backups for a reasonable period before routine overwriting or deletion.

PTHub will try to limit retained data to what is necessary and process it in accordance with the Privacy Policy.

#### 4. Subscriptions After Account Deletion

<details>
<summary>Bản gốc (VI) · 4. Subscription sau khi xóa tài khoản</summary>

Xóa tài khoản trong PTHub không nhất thiết tự động hủy subscription đã mua qua Apple App Store hoặc Google Play.

Nếu bạn có gói đang tự động gia hạn, bạn cần tự hủy qua tài khoản Apple hoặc Google tương ứng để tránh bị gia hạn/thu phí trong tương lai, trừ khi nền tảng có cơ chế khác được thông báo rõ.

Việc hoàn tiền hoặc hủy thanh toán qua Apple/Google tuân theo chính sách của Apple/Google.

</details>

Deleting an account in PTHub does not necessarily result in automatic cancellation of a subscription purchased through the Apple App Store or Google Play.

If you have an auto-renewing plan, you need to cancel it yourself through the corresponding Apple or Google account to avoid future renewals or charges, unless the platform has a different mechanism that is clearly communicated.

Refunds or payment cancellations through Apple or Google follow Apple’s or Google’s policies.

#### 5. Help With Account Deletion Requests

<details>
<summary>Bản gốc (VI) · 5. Hỗ trợ yêu cầu xóa tài khoản</summary>

PTHub ưu tiên cơ chế xóa tài khoản trực tiếp trong ứng dụng. Nếu bạn không thể đăng nhập, không còn cài ứng dụng hoặc cần hỗ trợ về yêu cầu xóa tài khoản/dữ liệu, vui lòng liên hệ email hỗ trợ.

PTHub có thể yêu cầu thông tin xác minh bổ sung để bảo vệ tài khoản và tránh xóa nhầm.

</details>

PTHub prioritizes in-app account deletion. If you cannot sign in, no longer have the app installed, or need help requesting deletion of your account or data, please email support.

PTHub may ask for additional verification information to protect the account and prevent accidental deletion.

### PART E — CONTACT

*Bản gốc (VI) · PHẦN E - LIÊN HỆ*

#### Contact

<details>
<summary>Bản gốc (VI) · Liên hệ</summary>

Nếu bạn có câu hỏi, phản hồi hoặc yêu cầu liên quan đến Điều khoản, Chính sách bảo mật, subscription hoặc dữ liệu cá nhân, vui lòng liên hệ:

Email: [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

© 2026 PTHub. Bản quyền thuộc về PTHub.

</details>

If you have questions, feedback, or requests about the Terms, Privacy Policy, subscriptions, or personal data, please contact us.

Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com)

© 2026 PTHub. PTHub owns the copyright.

## Báo cáo rà soát lần cuối

Đã hiệu chỉnh 14 đơn vị EN và giữ nguyên “Confirm deletion” tại C.1 theo xác nhận của PM. Các đơn vị còn lại giữ nguyên. Bản EN được đối chiếu với HTML tiếng Việt và giữ nguyên nội dung, quyền, nghĩa vụ, điều kiện, ngoại lệ và phạm vi trách nhiệm theo nghĩa PM đã xác nhận.

### Bảy quyết định của PM

| Vị trí | Trạng thái | Câu hoặc cụm EN cuối cùng |
| --- | --- | --- |
| A.5 · terms/index.html:184 | Đã áp dụng phạm vi hiển thị công khai của hồ sơ HLV. | temporarily hide Trainer profiles from public view |
| A.6 · terms/index.html:201 | Đã áp dụng hai nhóm mục đích giữ dữ liệu. | When the client management relationship ends, some historical data may be retained to preserve the integrity of training history and progress, and for reporting, audits, support, or legal obligations. |
| A.9 · terms/index.html:258 | Đã áp dụng điều kiện vi phạm pháp luật cho cả ba nhóm hành vi. | Conducting unlawful transactions, unlawfully enticing others, or otherwise engaging in unlawful conduct. |
| A.12 · terms/index.html:307 | Đã áp dụng quyền sử dụng tính năng nâng cao. | The right to create or manage training schedules, workout sessions, exercises, or training packages, or to use advanced features. |
| B.1.2 · privacy/index.html:112 | Đã áp dụng điều kiện chỉ cho thông tin liên hệ công khai, với chủ thể là người đọc. | Photos, posts, and timelines, as well as public contact information if you provide it. |
| C.1 · privacy/index.html:314 | Đã xác nhận giữ nguyên bước cuối. | Confirm deletion |
| C.3 · privacy/index.html:342 | Đã áp dụng cho quan hệ quản lý đang hoạt động và đã kết thúc. | Data belonging to other clients or trainers, or associated with client management relationships that are active or have ended. |

### Các hiệu chỉnh bổ sung

| Vị trí | Câu hoặc cụm EN cuối cùng |
| --- | --- |
| Footer · index.html:171 | Train with data. Manage systematically. |
| Alt text ảnh quản lý buổi tập · index.html:138 | Workout session management screen on PTHub |
| Thông tin sai lệch · terms/index.html:178, 396 | inaccurate or misleading information |
| Từ chuyển ý · terms/index.html:284 | However, you grant PTHub the right to use, store, back up, display, process, transmit, and distribute that content to the extent needed to operate, secure, support, and improve the service. |
| Cam kết · terms/index.html:286 | You undertake not to post or enter content in PTHub that does any of the following. |
| Tính toàn vẹn lịch sử · terms/index.html:315 | Existing data may still be retained in accordance with the data policy and to preserve the integrity of historical data. |
| Quyền lợi của bạn · terms/index.html:434 | If an important change affects your rights or benefits, PTHub will try to notify you in the App or by an appropriate means. |

### Alt text gốc lệch với ảnh

Hai bản EN trong bảng nhãn ảnh bám theo mô tả trong HTML. Đây là hai sai lệch ở nguồn đã ghi nhận từ vòng trước.

- **app-discover.jpeg** · Source mô tả màn hình khám phá HLV. Ảnh hiện là màn hình tiến trình của học viên. Vị trí index.html:132.
- **app-trainer-profile.jpeg** · Source mô tả màn hình hồ sơ và tiến trình tập luyện. Ảnh hiện là lịch dạy. Vị trí index.html:135.

Không còn điểm diễn giải bản dịch nào chờ xác nhận riêng trong lần rà soát này. Chỉ cập nhật tài liệu review. HTML, CSS, JavaScript, nội dung VI và sáu ảnh được giữ nguyên. Chưa triển khai công tắc và chưa deploy.

## Báo cáo rà soát vòng trước

### Phạm vi và số lượng

Đã đối chiếu trực tiếp ba trang HTML, nhãn động trong JavaScript và văn bản thực tế do CSS hiển thị. Đơn vị đếm là một hàng đối chiếu giao diện hoặc metadata, một tiêu đề, một đoạn văn hoặc một bullet pháp lý. Các chuỗi giống nhau và được dùng chung tính theo hàng đối chiếu. Một lời mời liên hệ và dòng email đi kèm tính chung một đơn vị. Các số thứ tự 01–04 của danh sách tính năng được giữ nguyên. Sáu ảnh và chữ trong ảnh nằm ngoài số liệu dịch.

| Phạm vi | Đã đối chiếu | Giữ nguyên | Hiệu chỉnh |
| --- | ---: | ---: | ---: |
| Giao diện và metadata | 74 | 53 | 21 |
| Nội dung pháp lý | 324 | 225 | 99 |
| **Tổng** | **398** | **278** | **120** |

### Chi tiết các hiệu chỉnh

Bảng ghi các hiệu chỉnh của vòng trước. Bản EN hiện hành nằm trong các mục nội dung phía trên. Cột tiếng Việt trích từ HTML hoặc JavaScript và hiển thị nội dung sau khi giải mã ký tự HTML. Hàng cuối ghi nội dung ngoài source đã gỡ khỏi bản nháp và không tính vào số liệu dịch.

| Vị trí trong source | Nguyên văn VI | Bản EN trước khi sửa | Lỗi dịch | Bản EN sau khi sửa |
| --- | --- | --- | --- | --- |
| index.html:170<br>terms/index.html:522<br>privacy/index.html:412 | © 2026 PTHub. Bản quyền thuộc về PTHub. | © 2026 PTHub. All rights reserved. | Đổi tuyên bố về chủ sở hữu bản quyền thành tuyên bố bảo lưu mọi quyền. | © 2026 PTHub. PTHub owns the copyright. |
| terms/index.html:503<br>privacy/index.html:393 | PTHub là nền tảng công nghệ hỗ trợ kết nối người tập và huấn luyện viên cá nhân, đồng thời hỗ trợ quản lý hoạt động huấn luyện. | PTHub is a technology platform that helps people connect with personal trainers and manage their training activities. | Dùng “their” khiến ý hỗ trợ quản lý bị giới hạn vào hoạt động của người tập. | PTHub is a technology platform that helps people who train connect with personal trainers and supports the management of training activities. |
| index.html:6 | PTHub kết nối người tập và huấn luyện viên cá nhân trên một nền tảng thể hình hiện đại. | PTHub connects people with personal trainers on a modern fitness platform. | Mất đối tượng người tập khi dịch thành “people” nói chung. | PTHub connects people who train with personal trainers on a modern fitness platform. |
| index.html:68 | Tập luyện có hệ thống. | Train with a plan. | “With a plan” chuyển ý có hệ thống thành có kế hoạch. | Train systematically. |
| index.html:69 | PTHub giúp bạn tìm kiếm và kết nối với huấn luyện viên Gym, Yoga, Boxing và nhiều bộ môn thể thao khác. Đồng thời hỗ trợ quản lý lịch tập, lưu giữ nhật ký và theo dõi hành trình tập luyện trên một nền tảng. | Find and connect with trainers in gym training, yoga, boxing, and other sports. Manage your training schedule, keep a workout log, and track your progress in one place. | Bỏ chủ thể PTHub và vai trò hỗ trợ. Thiếu “nhiều” và đổi hành trình tập luyện thành tiến độ. | PTHub helps you find and connect with trainers in gym training, yoga, boxing, and many other sports. It also helps you manage your training schedule, keep a workout log, and track your training journey on one platform. |
| index.html:82 | Một ứng dụng cho PT và người tập. | One app for trainers and fitness enthusiasts. | “Fitness enthusiasts” thu hẹp người tập thành người có đam mê thể hình. | One app for trainers and people who train. |
| index.html:83 | Kết nối trực tiếp, quản lý tập luyện tập trung và theo dõi tiến độ rõ ràng. | Connect directly, manage training in one place, and see progress at a glance. | “At a glance” thêm ý thấy ngay và mất hành động theo dõi. | Connect directly, manage training in one place, and track progress clearly. |
| index.html:91 | 01 / NGƯỜI TẬP | 01 / FOR PEOPLE WHO TRAIN | Thêm giới từ “for” vào nhãn chỉ đối tượng. | 01 / PEOPLE WHO TRAIN |
| index.html:95 | Kết nối trực tiếp, nhận lịch tập, theo dõi chỉ số cơ thể và lưu giữ lịch sử tập luyện qua từng giai đoạn. | Connect directly with trainers, receive your training schedule, track body measurements, and keep a record of each stage of your training. | Thêm đối tượng được kết nối, thu hẹp chỉ số cơ thể thành số đo và mất ý lưu lịch sử tập luyện. | Connect directly, receive your training schedule, track body metrics, and keep a training history through each stage. |
| index.html:107 | Dù bạn là PT Gym, HLV Yoga, Boxing hay huấn luyện các bộ môn khác, PTHub hỗ trợ xây dựng hồ sơ, quản lý học viên, sắp xếp lịch tập, giao buổi tập và theo dõi tiến độ. | Whether you coach gym training, yoga, boxing, or another discipline, PTHub helps you build a profile, manage clients, schedule training, assign workout sessions, and track progress. | Mất phân biệt PT Gym và các vai trò HLV còn lại. | Whether you are a gym personal trainer, a yoga or boxing trainer, or coach another discipline, PTHub helps you build a profile, manage clients, arrange training schedules, assign workout sessions, and track progress. |
| index.html:121 | Từ tìm kiếm huấn luyện viên đến quản lý lịch tập, nhật ký và tiến độ, PTHub giúp người tập và HLV theo dõi hoạt động huấn luyện tập trung trên một nền tảng. | From finding a trainer to managing schedules, workout logs, and progress, PTHub gives trainers and the people they coach one place to keep track of training. | “The people they coach” thu hẹp người tập thành học viên. “Schedules” bỏ loại lịch cụ thể. | From finding trainers to managing training schedules, workout logs, and progress, PTHub helps people who train and trainers track coaching activities in one place. |
| index.html:151 | PTHub – Huấn luyện viên quanh bạn. Kết nối người tập với huấn luyện viên Gym, Yoga, Boxing và nhiều bộ môn thể thao khác, đồng thời hỗ trợ quản lý và theo dõi hành trình tập luyện. | PTHub — Trainers near you. Connect with trainers in gym training, yoga, boxing, and other sports. Manage your training and track your progress. | Bỏ đối tượng người tập, vai trò hỗ trợ và mức độ “nhiều”. Đổi hành trình thành tiến độ. | PTHub — Trainers near you. PTHub connects people who train with trainers in gym training, yoga, boxing, and many other sports, and also helps manage and track the training journey. |
| index.html:171 | Tập luyện có dữ liệu. Quản lý có hệ thống. | Train with data. Keep your training organized. | “Keep your training organized” chuyển ý quản lý có hệ thống thành giữ cho việc tập của người đọc ngăn nắp. | Train with data. Manage training systematically. |
| index.html:73 | PTHub kết nối người tập với huấn luyện viên quanh bạn | PTHub connects people with trainers near them | Đổi ngôi “quanh bạn” thành “near them” và bỏ đối tượng người tập. | PTHub connects people who train with trainers near you |
| index.html:88 | Màn hình PTHub dành cho người tập tìm kiếm huấn luyện viên | PTHub screen for finding trainers | Bỏ đối tượng người tập trong mô tả ảnh. | PTHub screen for people who train to find trainers |
| index.html:130 | Các vị trí dành cho ảnh chụp màn hình ứng dụng | PTHub app screenshots | Bỏ ý các vị trí dành cho ảnh và thêm tên PTHub. | Spaces for app screenshots |
| index.html:132 | Màn hình khám phá huấn luyện viên trên PTHub | PTHub client progress screen with a weight chart and activity timeline | Mô tả ảnh thực tế thay cho alt tiếng Việt. | Trainer discovery screen on PTHub |
| index.html:135 | Màn hình hồ sơ và tiến trình tập luyện trên PTHub | PTHub trainer schedule with upcoming client sessions | Mô tả ảnh thực tế thay cho alt tiếng Việt. | Profile and training progress screen on PTHub |
| index.html:138 | Màn hình quản lý buổi tập trên PTHub | PTHub workout session with exercise details, sets, and reps | Thêm tên PTHub và chi tiết bài tập, sets, reps. Mất ý quản lý buổi tập. | Workout session management screen |
| terms/index.html:6 | Điều khoản sử dụng dịch vụ PTHub và các điều khoản bổ sung cho Store, bên thứ ba. | PTHub’s Terms of Service and supplemental terms for app stores and third-party services. | Tự giới hạn “bên thứ ba” thành dịch vụ bên thứ ba. | PTHub’s Terms of Service and supplemental terms for app stores and third parties. |
| privacy/index.html:68 | Cách PTHub thu thập, sử dụng, bảo vệ dữ liệu và quy trình xóa tài khoản, dữ liệu của người dùng. | How PTHub collects, uses, and protects data, and how users can delete their accounts and data. | Chuyển quy trình xóa tài khoản, dữ liệu thành hướng dẫn người dùng có thể tự xóa. | How PTHub collects, uses, and protects data, and the process for deleting users’ accounts and data. |
| terms/index.html:98 | • “Huấn luyện viên” hoặc “HLV” là Người dùng đăng ký hoặc được phê duyệt sử dụng chế độ Huấn luyện viên. | - “Trainer” means a User who applies for or is approved to use Trainer Mode. | Bỏ tên viết tắt HLV và đổi đăng ký sang nộp đơn. | - “Trainer” or “HLV” means a User who registers or is approved to use Trainer Mode. |
| terms/index.html:100 | • “Học viên” là Người dùng hoặc hồ sơ học viên được HLV quản lý trong ứng dụng. | - “Client” means a User or a client profile that a Trainer manages in the app. | Dùng thuật ngữ đã định nghĩa cho hồ sơ học viên. | - “Client” means a User or a Client Profile that a Trainer manages in the App. |
| terms/index.html:104 | • “Gói trả phí” là các gói dịch vụ dành cho HLV được cung cấp qua Apple App Store, Google Play hoặc các cơ chế hỗ trợ hợp lệ khác do PTHub cho phép. | - “Paid Plans” means service plans for Trainers offered through the Apple App Store, Google Play, or other valid arrangements permitted by PTHub. | Giữ tên thuật ngữ Paid Plan và chuyển “arrangements” về cơ chế hỗ trợ. | - “Paid Plan” means a service plan for Trainers offered through the Apple App Store, Google Play, or other valid support mechanisms permitted by PTHub. |
| terms/index.html:111 | PTHub là nền tảng công nghệ hỗ trợ kết nối, quản lý và vận hành hoạt động huấn luyện giữa HLV và học viên. | PTHub is a technology platform that helps Trainers and Clients connect and manage their coaching activities. | Thiếu ý vận hành hoạt động huấn luyện. | PTHub is a technology platform that helps Trainers and Clients connect and helps manage and run coaching activities between them. |
| terms/index.html:131 | • Quản lý gói tập, trạng thái học viên, bảo lưu hoặc hết hạn. | - Managing training packages, Client status, and package pauses or expiration. | Đồng bộ “bảo lưu” với cách gọi “on hold” trong app. | - Managing training packages, Client status, and package holds or expiration. |
| terms/index.html:139 | • Tiếp nhận báo cáo người dùng, phản hồi, yêu cầu hỗ trợ và xử lý vi phạm. | - Receiving user reports, feedback, and support requests, and handling violations. | “User reports” có thể được hiểu là mọi báo cáo do người dùng gửi. Nguồn nói báo cáo về người dùng. | - Receiving reports about users, feedback, and support requests, and handling violations. |
| terms/index.html:150 | Mọi thỏa thuận huấn luyện, lịch tập thực tế, chi phí ngoài ứng dụng, kết quả tập luyện, tranh chấp cá nhân hoặc rủi ro phát sinh giữa HLV và học viên thuộc trách nhiệm của các bên liên quan, trừ trường hợp pháp luật có quy định khác. | Unless otherwise required by law, the parties involved are responsible for their coaching arrangements, actual training schedules, off-app costs, training results, personal disputes, and risks arising between Trainers and Clients. | Dịch ngoại lệ thành trường hợp luật bắt buộc, hẹp hơn quy định khác của luật. | Unless otherwise provided by law, the parties involved are responsible for all coaching arrangements, actual training schedules, off-app costs, training results, personal disputes, and risks arising between Trainers and Clients. |
| terms/index.html:154 | 4. Điều kiện sử dụng tài khoản | 4. Account Requirements | Tiêu đề “Account Requirements” mất ý sử dụng tài khoản. | 4. Conditions for Using an Account |
| terms/index.html:155 | Bạn cam kết: | By using an account, you agree to the following. | Thêm điều kiện “By using an account” và làm nhẹ “cam kết” thành đồng ý. | You commit to the following. |
| terms/index.html:167 | Ứng dụng không dành cho người dưới 16 tuổi. Người dùng từ đủ 16 tuổi đến dưới 18 tuổi cần có sự đồng ý của cha mẹ hoặc người giám hộ hợp pháp khi sử dụng ứng dụng. | The App is not intended for anyone under 16. Users who are at least 16 but under 18 must have consent from a parent or legal guardian to use the App. | “Must” mạnh hơn cách quy định “cần có” trong nguồn. | The App is not intended for anyone under 16. Users who are at least 16 but under 18 need consent from a parent or legal guardian to use the App. |
| terms/index.html:172 | Khi đăng ký hoặc sử dụng chế độ HLV, bạn hiểu và đồng ý rằng: | When you apply for or use Trainer Mode, you understand and agree to the following. | “Apply” thêm ý nộp đơn vào hành động đăng ký. | When you sign up for or use Trainer Mode, you understand and agree to the following. |
| terms/index.html:178 | • Bạn không được mạo danh, cung cấp thông tin sai lệch, sử dụng chứng chỉ/bằng cấp không thuộc về mình hoặc gây hiểu nhầm về năng lực chuyên môn. | - You must not impersonate anyone, provide inaccurate information, use certificates or qualifications that do not belong to you, or misrepresent your professional abilities. | Đồng bộ “thông tin sai lệch” với mục A.17 và giữ ý “gây hiểu nhầm”. | - You must not impersonate anyone, provide false information, use certificates or degrees that do not belong to you, or give a misleading impression of your professional abilities. |
| terms/index.html:180 | • Bạn chịu trách nhiệm đối với nội dung lịch tập, hướng dẫn, ghi chú, bài tập, phản hồi và kế hoạch huấn luyện mà bạn tạo hoặc giao cho học viên. | - You are responsible for the training schedules, instructions, notes, exercises, feedback, and coaching plans you create or assign to Clients. | Bỏ đối tượng cụ thể “nội dung” mà HLV chịu trách nhiệm. | - You are responsible for the content of training schedules, instructions, notes, exercises, feedback, and coaching plans that you create or assign to Clients. |
| terms/index.html:184 | PTHub có thể phê duyệt, từ chối, tạm ẩn, khóa hoặc chấm dứt quyền HLV nếu phát hiện vi phạm, thông tin không phù hợp, hành vi gây hại, lạm dụng hoặc theo yêu cầu pháp luật. | PTHub may approve or deny Trainer access, temporarily hide a Trainer profile, or lock or terminate Trainer access if it finds violations, inappropriate information, harmful conduct, or abuse, or if required by law. | Tự chọn hồ sơ HLV làm đối tượng của “tạm ẩn”. | PTHub may approve, deny, temporarily hide, lock, or terminate Trainer permissions if it detects violations, inappropriate information, harmful conduct, or abuse, or if required by law. |
| terms/index.html:186 | Việc phê duyệt hoặc hiển thị hồ sơ HLV trên PTHub không đồng nghĩa với việc PTHub xác nhận bằng cấp, chứng chỉ, kinh nghiệm, năng lực chuyên môn hoặc bảo đảm kết quả huấn luyện của HLV. Người dùng và học viên cần tự đánh giá, cân nhắc và trao đổi rõ trước khi tham gia bất kỳ hoạt động huấn luyện nào. | Approval or display of a Trainer profile on PTHub does not mean PTHub verifies the Trainer’s qualifications, certifications, experience, or professional abilities or guarantees training results. Users and Clients should make their own assessment, consider their options, and communicate clearly before taking part in any training activity. | Dịch “cần” thành khuyến nghị “should” và thêm đối tượng “options”. | Approval or display of a Trainer profile on PTHub does not mean that PTHub verifies the Trainer’s degrees, certificates, experience, or professional abilities, or guarantees the Trainer’s coaching results. Users and Clients need to make their own assessment, consider the matter, and communicate clearly before taking part in any coaching activity. |
| terms/index.html:195 | • Hồ sơ học viên là trung tâm lưu trữ thông tin tập luyện, lịch tập, gói tập, tiến trình và dữ liệu liên quan. | - A Client Profile is the central record for training information, schedules, training packages, progress, and related data. | “Schedules” thiếu loại lịch, “central record” thiếu ý lưu trữ. | - A Client Profile is the central place for storing training information, training schedules, training packages, progress, and related data. |
| terms/index.html:197 | • Một HLV chỉ được truy cập/chỉnh sửa dữ liệu học viên trong phạm vi quan hệ quản lý hợp lệ và quyền hiện có. | - A Trainer may access or edit Client data only within the scope of a valid trainer–client relationship and the permissions currently granted. | “Trainer–client relationship” thiếu tính chất quản lý. “Currently granted” thêm điều kiện quyền đã được cấp. | - A Trainer may access or edit Client data only within the scope of a valid client management relationship and existing permissions. |
| terms/index.html:201 | • Khi quan hệ quản lý kết thúc, một số dữ liệu lịch sử có thể được giữ lại để đảm bảo tính toàn vẹn của lịch sử tập luyện, tiến trình, báo cáo, audit, hỗ trợ hoặc nghĩa vụ pháp lý. | - When the trainer–client relationship ends, some historical data may be retained to preserve the integrity of training history and progress records, or for reporting, audits, support, or legal obligations. | Thiếu tính chất quản lý của quan hệ. Tách “báo cáo, audit, hỗ trợ hoặc nghĩa vụ pháp lý” thành các mục đích riêng. | - When the client management relationship ends, some historical data may be retained to ensure the integrity of training history, progress, reports, audits, support, or legal obligations. |
| terms/index.html:203 | • HLV không được sử dụng dữ liệu học viên ngoài mục đích huấn luyện, hỗ trợ học viên hoặc mục đích đã được học viên đồng ý. | - Trainers must use Client data only for coaching, supporting the Client, or a purpose the Client has agreed to. | “Must use” có thể đọc thành nghĩa vụ phải dùng dữ liệu. Nguồn nêu điều cấm khi sử dụng. | - Trainers must not use Client data for any purpose other than coaching, supporting the Client, or a purpose the Client has agreed to. |
| terms/index.html:228 | Bạn hiểu rằng nội dung này chỉ có tính hỗ trợ quản lý và tham khảo. PTHub không bảo đảm rằng mọi bài tập, lịch tập hoặc hướng dẫn là phù hợp với thể trạng, bệnh lý, giới hạn vận động, mục tiêu hoặc điều kiện sức khỏe của từng cá nhân. | You understand that this content is intended for management and reference only. PTHub does not guarantee that any exercise, schedule, or instruction is suitable for an individual’s physical condition, medical conditions, mobility limitations, goals, or state of health. | “Does not guarantee that any” có thể phủ nhận với từng bài, trong khi nguồn nói “mọi”. “Schedules” mất loại lịch. | You understand that this content only supports management and serves as a reference. PTHub does not guarantee that every exercise, training schedule, or instruction is suitable for each individual’s physical condition, medical conditions, mobility limitations, goals, or state of health. |
| terms/index.html:230 | HLV chịu trách nhiệm về nội dung huấn luyện do mình tạo/giao. Học viên và Người dùng chịu trách nhiệm lắng nghe cơ thể, dừng tập khi có dấu hiệu bất thường và tham khảo ý kiến chuyên gia y tế khi cần. | Trainers are responsible for the coaching content they create or assign. Clients and Users are responsible for listening to their bodies, stopping exercise if they experience unusual symptoms, and consulting a healthcare professional when needed. | “Symptoms” thu hẹp dấu hiệu bất thường thành triệu chứng. | Trainers are responsible for the coaching content they create or assign. Clients and Users are responsible for listening to their bodies, stopping training if they notice any unusual signs, and consulting a healthcare professional when needed. |
| terms/index.html:237 | Trước khi bắt đầu bất kỳ chương trình tập luyện nào, đặc biệt nếu bạn có bệnh lý nền, chấn thương, đang mang thai, đang dùng thuốc hoặc có dấu hiệu sức khỏe bất thường, bạn nên tham khảo ý kiến bác sĩ hoặc chuyên gia có thẩm quyền. | Before starting any training program, you should consult a physician or qualified professional, especially if you have an underlying medical condition or injury, are pregnant, take medication, or experience unusual symptoms. | “Symptoms” thu hẹp dấu hiệu sức khỏe bất thường thành triệu chứng. | Before starting any training program, you should consult a physician or qualified professional, especially if you have an underlying medical condition or injury, are pregnant, are taking medication, or notice any unusual signs related to your health. |
| terms/index.html:239 | Bạn tự chịu trách nhiệm về quyết định tập luyện, cường độ tập luyện và mọi rủi ro liên quan đến sức khỏe, chấn thương hoặc tổn thất phát sinh từ việc sử dụng thông tin, lịch tập, bài tập hoặc hướng dẫn trong PTHub. | You are responsible for your decision to train, the intensity at which you train, and any health risks, injury, or loss arising from your use of information, schedules, exercises, or instructions in PTHub. | Bỏ sắc thái “tự” chịu trách nhiệm và loại lịch tập. | You are personally responsible for your decision to train, your training intensity, and any health risks, injuries, or losses arising from using information, training schedules, exercises, or instructions in PTHub. |
| terms/index.html:252 | • Gửi nội dung khiêu dâm, bạo lực, bất hợp pháp hoặc xâm phạm quyền người khác. | - Sending pornographic, violent, illegal, or rights-infringing content. | Thiếu đối tượng quyền của người khác. | - Sending pornographic, violent, or illegal content, or content that infringes on others’ rights. |
| terms/index.html:254 | • Thu thập, yêu cầu hoặc phát tán thông tin cá nhân nhạy cảm trái phép. | - Collecting, requesting, or distributing sensitive personal information without authorization. | “Without authorization” chuyển nghĩa trái phép thành thiếu sự cho phép. | - Unlawfully collecting, requesting, or distributing sensitive personal information. |
| terms/index.html:258 | • Giao dịch, dụ dỗ hoặc thực hiện hành vi vi phạm pháp luật. | - Engaging in transactions, soliciting others, or otherwise acting in violation of the law. | “Otherwise” tự áp điều kiện vi phạm pháp luật cho cả giao dịch và dụ dỗ. | - Conducting transactions, enticing others, or engaging in conduct that violates the law. |
| terms/index.html:260 | PTHub có quyền xử lý tài khoản, nội dung, báo cáo hoặc bằng chứng liên quan khi phát hiện vi phạm hoặc nhận được báo cáo hợp lệ. | PTHub may take action regarding accounts, content, reports, or related evidence if it detects a violation or receives a valid report. | “May” không diễn đạt quyền được nêu trong nguồn. | PTHub has the right to take action regarding accounts, content, reports, or related evidence if it detects a violation or receives a valid report. |
| terms/index.html:265 | Người dùng có thể gửi báo cáo người dùng, phản hồi hoặc yêu cầu hỗ trợ thông qua ứng dụng. | Users can report other users, submit feedback, or request support through the App. | Tự bổ sung điều kiện “other” cho đối tượng báo cáo. | Users can submit reports about users, provide feedback, or request support through the App. |
| terms/index.html:267 | PTHub có thể xem xét nội dung báo cáo, bằng chứng đính kèm, metadata liên quan, lịch sử xử lý và thông tin tài khoản cần thiết để: | PTHub may review the report, attached evidence, related metadata, handling history, and necessary account information for the following purposes. | “Review the report” thiếu ý nội dung báo cáo. | PTHub may review the content of the report, attached evidence, related metadata, handling history, and necessary account information for the following purposes. |
| terms/index.html:269 | • Đánh giá vi phạm. | - Assess potential violations. | Tự thêm mức độ “potential”. | - Assess violations. |
| terms/index.html:290 | • Xâm phạm quyền riêng tư, danh dự, uy tín, hình ảnh hoặc tài sản trí tuệ của người khác. | - Infringes another person’s privacy, dignity, reputation, image rights, or intellectual property. | “Image rights” bổ sung khái niệm quyền hình ảnh thay cho “hình ảnh”. “Dignity” lệch “danh dự”. | - Infringes on others’ privacy, honor, reputation, image, or intellectual property. |
| terms/index.html:292 | • Gây hại, lừa đảo, sai lệch, thù ghét, khiêu dâm, bạo lực hoặc không phù hợp với mục đích của ứng dụng. | - Is harmful, fraudulent, misleading, hateful, pornographic, violent, or inconsistent with the purpose of the App. | “Misleading” không bao quát nội dung sai lệch mà không gây hiểu nhầm. | - Is harmful, fraudulent, inaccurate, hateful, pornographic, violent, or inconsistent with the purpose of the App. |
| terms/index.html:294 | • Chứa mã độc, spam hoặc nội dung gây ảnh hưởng đến hệ thống. | - Contains malicious code, spam, or content that interferes with the system. | “Interferes” thu hẹp nội dung gây ảnh hưởng thành gây cản trở. | - Contains malicious code, spam, or content that affects the system. |
| terms/index.html:300 | 12. Gói dùng thử, gói trả phí và quyền lợi subscription | 12. Trials, Paid Plans, and Subscription Benefits | “Trials” bỏ đối tượng là gói. | 12. Trial Plans, Paid Plans, and Subscription Benefits |
| terms/index.html:301 | PTHub có thể cung cấp gói dùng thử và các gói trả phí cho HLV, bao gồm nhưng không giới hạn ở Basic, Pro và Scale. | PTHub may offer trial plans and Paid Plans for Trainers, such as Basic, Pro, and Scale, among others. | Giữ cụm pháp lý nêu rõ danh sách không giới hạn. | PTHub may offer trial plans and Paid Plans for Trainers, including but not limited to Basic, Pro, and Scale. |
| terms/index.html:303 | Quyền lợi của từng gói có thể bao gồm: | Plan benefits may include the following. | Mất phạm vi “từng gói”. | The benefits of each plan may include the following. |
| terms/index.html:305 | • Số lượng học viên có thể quản lý. | - The number of Clients a Trainer can manage. | Tự chỉ định Trainer là chủ thể trong bullet nơi nguồn không lặp chủ thể. | - The number of Clients that can be managed. |
| terms/index.html:307 | • Quyền tạo/quản lý lịch tập, buổi tập, bài tập, gói tập hoặc tính năng nâng cao. | - The ability to create or manage training schedules, workout sessions, exercises, training packages, or advanced features. | “Ability” chuyển quyền thành khả năng. Nguồn không nêu riêng quyền truy cập tính năng nâng cao. | - The right to create or manage training schedules, workout sessions, exercises, training packages, or advanced features. |
| terms/index.html:315 | Khi subscription hết hạn, bị hủy, bị thu hồi hoặc không còn đủ điều kiện, một số chức năng của HLV có thể chuyển sang chế độ chỉ đọc hoặc bị giới hạn. Dữ liệu hiện có có thể vẫn được giữ lại theo chính sách dữ liệu và để đảm bảo tính toàn vẹn lịch sử. | When a subscription expires, is canceled, is revoked, or is no longer eligible, some Trainer features may become read-only or limited. Existing data may be retained under the data policy and to preserve the integrity of historical records. | Bỏ “vẫn” và thêm đối tượng “records” vào tính toàn vẹn lịch sử. | When a subscription expires, is canceled, is revoked, or is no longer eligible, some Trainer features may become read-only or limited. Existing data may still be retained in accordance with the data policy and to preserve the integrity of the history. |
| terms/index.html:320 | Các gói trả phí trong ứng dụng có thể được thanh toán thông qua Apple App Store hoặc Google Play tùy nền tảng thiết bị. | Paid Plans in the App may be purchased through the Apple App Store or Google Play, depending on your device platform. | “Purchased” đổi thanh toán thành mua. | Paid Plans in the App may be paid for through the Apple App Store or Google Play, depending on the device platform. |
| terms/index.html:326 | • Gói có thể tự động gia hạn theo chu kỳ cho đến khi bạn hủy theo quy trình của Apple hoặc Google. | - The plan may renew automatically each billing cycle until you cancel through Apple’s or Google’s process. | Thêm “billing” vào nơi nguồn chỉ nói chu kỳ. | - The plan may renew automatically according to its cycle until you cancel through Apple’s or Google’s process. |
| terms/index.html:328 | • Việc hủy gói, quản lý phương thức thanh toán, yêu cầu hoàn tiền hoặc tranh chấp thanh toán có thể phải thực hiện thông qua tài khoản Apple hoặc Google của bạn. | - You may need to use your Apple or Google account to cancel your plan, manage your payment method, request a refund, or dispute a charge. | “Dispute a charge” thu hẹp tranh chấp thanh toán thành tranh chấp một khoản phí. | - You may have to use your Apple or Google account to cancel the plan, manage your payment method, request a refund, or handle a payment dispute. |
| terms/index.html:330 | • Sau khi hủy tự động gia hạn, bạn thường vẫn có thể sử dụng quyền lợi đã trả tiền cho đến hết thời gian gói hiện tại, trừ trường hợp hoàn tiền, thu hồi hoặc chính sách của Apple/Google quy định khác. | - After canceling automatic renewal, you can generally use the benefits you paid for until the current plan period ends, unless a refund, revocation, or Apple or Google policy specifies otherwise. | Cấu trúc cũ gắn “specifies otherwise” cả với hoàn tiền và thu hồi. | - After canceling automatic renewal, you can generally still use the benefits you paid for until the current plan period ends, except in cases of a refund or revocation, or where Apple or Google policy provides otherwise. |
| terms/index.html:338 | 14. Hoàn tiền, hủy gói và trạng thái thanh toán | 14. Refunds, Cancellations, and Payment Status | Bỏ đối tượng “gói” trong hủy gói. | 14. Refunds, Plan Cancellations, and Payment Status |
| terms/index.html:339 | Việc hủy gói hoặc yêu cầu hoàn tiền đối với giao dịch qua Apple App Store hoặc Google Play phải tuân theo chính sách và quy trình của Apple hoặc Google. | Canceling a plan or requesting a refund for an Apple App Store or Google Play transaction is subject to Apple’s or Google’s policies and procedures. | “Is subject to” làm mờ cách diễn đạt bắt buộc “phải tuân theo”. | Canceling a plan or requesting a refund for an Apple App Store or Google Play transaction must follow Apple’s or Google’s policies and procedures. |
| terms/index.html:349 | • Thời gian gia hạn thanh toán. | - Billing grace period. | Bộ nhãn tiếng Anh của app gọi trạng thái này là “Payment grace period”. | - Payment grace period. |
| terms/index.html:359 | PTHub sẽ cập nhật quyền lợi trong ứng dụng dựa trên thông tin nhận được từ Apple/Google và hệ thống nội bộ. Trong một số trường hợp, việc cập nhật quyền lợi có thể bị trễ do hệ thống store, mạng, webhook, xác minh giao dịch hoặc lỗi kỹ thuật. | PTHub updates in-app benefits based on information from Apple or Google and its internal systems. In some cases, updates may be delayed due to store systems, network issues, webhooks, transaction verification, or technical errors. | Bỏ cam kết “sẽ” và tự chọn “its” cho hệ thống nội bộ. | PTHub will update in-app benefits based on information received from Apple or Google and internal systems. In some cases, benefit updates may be delayed due to store systems, the network, webhooks, transaction verification, or technical errors. |
| terms/index.html:365 | 15. Cấp quyền thủ công bởi Admin | 15. Manual Access Granted by Administrators | Tiêu đề cũ diễn đạt quyền truy cập đã được cấp thay cho hành động cấp quyền. | 15. Manual Granting of Access by Administrators |
| terms/index.html:372 | • Bồi thường thời gian sử dụng. | - Compensating for lost usage time. | Thêm điều kiện thời gian sử dụng đã bị mất. | - Compensation for usage time. |
| terms/index.html:378 | Việc cấp quyền thủ công không phải là giao dịch mua qua Apple hoặc Google, không tự động tạo thanh toán, không bảo đảm hoàn tiền và có thể được ghi nhận trong hệ thống audit nội bộ. PTHub có quyền từ chối hoặc thu hồi quyền thủ công nếu phát hiện nhầm lẫn, lạm dụng hoặc vi phạm. | Manually granted access is not a purchase through Apple or Google, does not automatically generate a charge, and does not guarantee a refund. It may be recorded in the internal audit system. PTHub may deny or revoke manually granted access if it identifies an error, abuse, or a violation. | Dịch “có quyền” thành “may”. | Manually granted access is not a purchase through Apple or Google, does not automatically generate a payment, and does not guarantee a refund. It may be recorded in the internal audit system. PTHub has the right to deny or revoke manually granted access if it detects an error, abuse, or a violation. |
| terms/index.html:387 | PTHub không chịu trách nhiệm đối với giao dịch ngoài ứng dụng giữa HLV và học viên, trừ trường hợp pháp luật có quy định khác. | PTHub is not responsible for off-app transactions between Trainers and Clients unless otherwise required by law. | “Required by law” hẹp hơn trường hợp luật có quy định khác. | PTHub is not responsible for off-app transactions between Trainers and Clients unless otherwise provided by law. |
| terms/index.html:396 | • Cung cấp thông tin sai lệch. | - Provided inaccurate or misleading information. | Bản cũ diễn giải một nhóm thông tin sai lệch thành hai nhóm riêng. | - Provided false information. |
| terms/index.html:400 | • Xâm phạm quyền riêng tư, dữ liệu hoặc quyền lợi của người khác. | - Infringed another person’s privacy, data rights, or other interests. | Tự bổ sung “rights” sau dữ liệu và “other” trước quyền lợi. | - Infringed on others’ privacy, data, or interests. |
| terms/index.html:423 | • Gián đoạn hệ thống, lỗi mạng, lỗi thiết bị, lỗi bên thứ ba hoặc mất dữ liệu ngoài kiểm soát hợp lý. | - System outages, network errors, device errors, third-party errors, or data loss beyond PTHub’s reasonable control. | “Outages” hẹp hơn mọi gián đoạn hệ thống. | - System disruptions, network errors, device errors, third-party errors, or data loss beyond PTHub’s reasonable control. |
| terms/index.html:434 | Nếu thay đổi quan trọng ảnh hưởng đến quyền lợi của bạn, PTHub sẽ cố gắng thông báo trong ứng dụng hoặc bằng phương thức phù hợp. Việc tiếp tục sử dụng PTHub sau khi thay đổi có hiệu lực đồng nghĩa với việc bạn chấp nhận nội dung đã cập nhật. | If a material change affects your rights or benefits, PTHub will make efforts to notify you in the App or by another appropriate means. By continuing to use PTHub after a change takes effect, you accept the updated provisions. | Tách quyền lợi thành “rights or benefits”, đồng thời đổi “nội dung” thành “provisions”. | If an important change affects your interests, PTHub will try to notify you in the App or by an appropriate means. Continuing to use PTHub after the change takes effect means you accept the updated content. |
| terms/index.html:441 | Mọi tranh chấp sẽ được ưu tiên giải quyết thông qua thương lượng thiện chí. Nếu không đạt được thỏa thuận, tranh chấp sẽ được giải quyết tại cơ quan có thẩm quyền theo quy định pháp luật Việt Nam. | The parties will first seek to resolve any dispute through good-faith negotiations. If they cannot reach an agreement, the dispute will be resolved by a competent authority as provided under Vietnamese law. | Tự gán hành động thương lượng cho “the parties” và đổi cách diễn đạt sự ưu tiên. | Priority will be given to resolving all disputes through good-faith negotiations. If no agreement is reached, the dispute will be resolved by a competent authority as provided under Vietnamese law. |
| terms/index.html:456 | • Bạn cần quản lý subscription Apple trong tài khoản Apple ID/App Store của mình. | - You must manage your Apple subscription through your Apple ID or App Store account. | “Must” làm mạnh mức độ của “cần”. | - You need to manage your Apple subscription in your Apple ID or App Store account. |
| terms/index.html:469 | • Bạn cần quản lý subscription Google Play trong tài khoản Google Play của mình. | - You must manage your Google Play subscription through your Google Play account. | “Must” làm mạnh mức độ của “cần”. | - You need to manage your Google Play subscription in your Google Play account. |
| terms/index.html:478 | PTHub không chịu trách nhiệm đối với lỗi, gián đoạn, thay đổi chính sách hoặc sự cố nằm ngoài kiểm soát hợp lý của PTHub do bên thứ ba gây ra, trừ trường hợp pháp luật có quy định khác. | PTHub is not liable for errors, outages, policy changes, or incidents caused by a third party that are beyond PTHub’s reasonable control, unless otherwise required by law. | “Outages” hẹp hơn “gián đoạn”. “Required by law” hẹp hơn ngoại lệ khi luật có quy định khác. | PTHub is not liable for errors, disruptions, policy changes, or incidents caused by a third party that are beyond PTHub’s reasonable control, unless otherwise provided by law. |
| terms/index.html:486 | Nếu bạn có câu hỏi, phản hồi hoặc yêu cầu liên quan đến Điều khoản, Chính sách bảo mật, subscription hoặc dữ liệu cá nhân, vui lòng liên hệ:<br><br>Email: pthub.vn@gmail.com | If you have questions, feedback, or requests about the Terms of Service, Privacy Policy, subscriptions, or personal data, please email [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com). | Gộp đoạn mời liên hệ và dòng email. | If you have questions, feedback, or requests about the Terms, Privacy Policy, subscriptions, or personal data, please contact us.<br><br>Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com) |
| terms/index.html:490 | © 2026 PTHub. Bản quyền thuộc về PTHub. | © 2026 PTHub. All rights reserved. | Đổi tuyên bố về chủ sở hữu bản quyền thành tuyên bố bảo lưu mọi quyền. | © 2026 PTHub. PTHub owns the copyright. |
| privacy/index.html:98 | • Email, số điện thoại nếu được cung cấp. | - Email address and phone number, if provided. | Dấu phẩy trước “if provided” chuyển điều kiện sang cả cụm email và số điện thoại. | - Email address, phone number if provided. |
| privacy/index.html:112 | • Ảnh, bài đăng, timeline, thông tin liên hệ công khai nếu bạn cung cấp. | - Photos, posts, timeline, and public contact information, if you provide them. | Dấu phẩy và đại từ “them” tự chọn điều kiện cung cấp cho cả danh sách. | - Photos, posts, timeline, and public contact information if provided. |
| privacy/index.html:124 | • Gói tập, trạng thái gói, ngày bắt đầu/kết thúc/bảo lưu/hết hạn. | - Training packages, package status, and start, end, pause, and expiration dates. | Đồng bộ “bảo lưu” với thuật ngữ “on hold” trong app. | - Training packages, package status, and start, end, hold, and expiration dates. |
| privacy/index.html:134 | PTHub có thể lưu dữ liệu cần thiết để xác minh và vận hành gói trả phí, bao gồm: | PTHub may retain the data needed to verify and administer paid plans, including the following. | “Retain” nghiêng về giữ lại dữ liệu đã có, trong khi nguồn dùng “lưu”. | PTHub may store the data needed to verify and operate paid plans, including the following. |
| privacy/index.html:140 | • Mã sản phẩm Apple/Google. | - Apple and Google product IDs. | Đổi dấu gạch chéo trong tên nguồn mã sản phẩm thành phép nối “and”. | - Apple/Google product IDs. |
| privacy/index.html:146 | • Dữ liệu hỗ trợ vận hành Payment Ops và xử lý lỗi. | - Data needed for payment operations and troubleshooting. | Bỏ nguyên tên “Payment Ops” và thêm mức “needed”. | - Data that supports Payment Ops and troubleshooting. |
| privacy/index.html:148 | PTHub không lưu trữ đầy đủ thông tin thẻ thanh toán của bạn. Việc thanh toán qua Apple/Google được xử lý bởi Apple/Google theo chính sách của họ. | PTHub does not store your full payment card details. Apple and Google process payments made through their platforms under their own policies. | Tự gộp Apple và Google làm đồng chủ thể xử lý và thay “qua Apple/Google” bằng “their platforms”. | PTHub does not store your full payment card details. Payments made through Apple/Google are processed by Apple/Google under their policies. |
| privacy/index.html:154 | • Báo cáo người dùng, lý do báo cáo, mô tả, ảnh bằng chứng nếu có. | - User reports, reasons for reporting, descriptions, and photos submitted as evidence, if any. | Làm rõ báo cáo về người dùng và giữ “nếu có” cho ảnh bằng chứng. | - Reports about users, reasons for reporting, descriptions, and photos submitted as evidence, if any. |
| privacy/index.html:164 | • FCM/push token. | - Firebase Cloud Messaging (FCM) or other push notification tokens. | Tự mở rộng FCM và thêm “other”. | - FCM/push tokens. |
| privacy/index.html:181 | • Cung cấp chức năng HLV, học viên, lịch tập, tiến trình, chat và thông báo. | - Provide trainer, client, scheduling, progress tracking, chat, and notification features. | “Scheduling” không ghi rõ loại lịch. | - Provide trainer, client, training schedule, progress, chat, and notification features. |
| privacy/index.html:196 | PTHub có thể chia sẻ hoặc xử lý dữ liệu thông qua các bên thứ ba cần thiết để vận hành dịch vụ, bao gồm: | PTHub may share or process data through third parties as needed to operate the service, including the following. | Gắn sự cần thiết vào cách xử lý dữ liệu, thay vì vào các bên thứ ba. | PTHub may share or process data through third parties needed to operate the service, including the following. |
| privacy/index.html:198 | • Firebase/Google cho xác thực, thông báo, hạ tầng hoặc dịch vụ kỹ thuật. | - Firebase and Google for authentication, notifications, infrastructure, or technical services. | Đổi nguyên cách gọi “Firebase/Google” thành hai bên nối bằng “and”. | - Firebase/Google for authentication, notifications, infrastructure, or technical services. |
| privacy/index.html:212 | Tin nhắn trong ứng dụng có thể được xử lý bởi dịch vụ chat bên thứ ba để cung cấp chức năng nhắn tin. PTHub không chủ động giám sát mọi nội dung tin nhắn, nhưng có thể xử lý dữ liệu cần thiết khi có báo cáo vi phạm, yêu cầu hỗ trợ, nghĩa vụ pháp lý hoặc lý do an toàn hệ thống. | A third-party chat service may process in-app messages to provide messaging. PTHub does not proactively monitor all message content, but may process data as needed in response to a violation report, a support request, a legal obligation, or a system security concern. | Đổi “khi có” thành “in response to”, thu hẹp lý do an toàn thành một mối lo về bảo mật. | A third-party chat service may process in-app messages to provide messaging. PTHub does not proactively monitor all message content, but may process necessary data when there is a violation report, a support request, a legal obligation, or a reason related to system safety. |
| privacy/index.html:217 | Tùy chức năng và quyền truy cập: | Access depends on the feature and the applicable permissions. | Thêm “applicable” vào quyền truy cập. | Access depends on the feature and access permissions. |
| privacy/index.html:221 | • HLV có thể xem/quản lý dữ liệu học viên trong phạm vi quan hệ quản lý hợp lệ. | - Trainers can view or manage client data within the scope of a valid trainer–client relationship. | “Trainer–client relationship” thiếu ý quan hệ quản lý hợp lệ. | - Trainers can view or manage client data within the scope of a valid client management relationship. |
| privacy/index.html:234 | Tuy nhiên, không có hệ thống điện tử nào an toàn tuyệt đối. Bạn cần tự bảo vệ tài khoản, thiết bị và thông tin đăng nhập của mình. | No electronic system is completely secure. You are responsible for protecting your account, device, and sign-in information. | Chuyển “cần tự bảo vệ” thành một tuyên bố trách nhiệm. | No electronic system is completely secure, however. You need to protect your own account, device, and sign-in information. |
| privacy/index.html:236 | Dữ liệu có thể được lưu trữ hoặc xử lý trên máy chủ, dịch vụ cloud hoặc nhà cung cấp hạ tầng đặt tại Việt Nam hoặc ngoài lãnh thổ Việt Nam, tùy theo hạ tầng kỹ thuật được sử dụng. | Data may be stored or processed on servers, cloud services, or other infrastructure in or outside Vietnam, depending on the infrastructure used. | Đổi nhà cung cấp thành hạ tầng nói chung và bỏ tính chất kỹ thuật. | Data may be stored or processed on servers or through cloud services or infrastructure providers in or outside Vietnam, depending on the technical infrastructure used. |
| privacy/index.html:247 | • Đảm bảo tính toàn vẹn của dữ liệu học viên, lịch tập, tiến trình và subscription. | - Preserve the integrity of client records, training schedules, progress data, and subscription data. | “Client records” hẹp hơn dữ liệu học viên. | - Preserve the integrity of client data, training schedules, progress, and subscriptions. |
| privacy/index.html:272 | Một số yêu cầu có thể bị giới hạn nếu dữ liệu cần được giữ lại để tuân thủ pháp luật, bảo vệ quyền lợi hợp pháp, xử lý tranh chấp, chống gian lận, bảo mật, audit hoặc duy trì tính toàn vẹn của dữ liệu hệ thống. | Some requests may be limited if data must be retained to comply with the law, protect lawful interests, resolve disputes, prevent fraud, maintain security, support audits, or preserve the integrity of system data. | “Must be retained” mạnh hơn mức “cần được giữ lại”. | Some requests may be limited if data needs to be retained to comply with the law, protect lawful interests, resolve disputes, prevent fraud, maintain security, support audits, or preserve the integrity of system data. |
| privacy/index.html:288 | • Tin nhắn hoặc liên hệ. | - Messages or contact activity. | “Contact activity” thêm hoạt động làm đối tượng thông báo. | - Messages or contact. |
| privacy/index.html:292 | • Báo cáo, phản hồi, hệ thống hoặc bảo mật. | - Reports, feedback, system updates, or security. | “System updates” thu hẹp hệ thống thành thông tin cập nhật. | - Reports, feedback, the system, or security. |
| privacy/index.html:301 | Nếu bạn có câu hỏi về Điều khoản hoặc Chính sách này, vui lòng liên hệ:<br><br>Email: pthub.vn@gmail.com | If you have questions about the Terms or this Policy, please email [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com). | Gộp lời mời liên hệ và dòng email. | If you have questions about the Terms or this Policy, please contact us.<br><br>Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com) |
| privacy/index.html:312 | Người dùng có thể tự xóa tài khoản trực tiếp trong ứng dụng theo quy trình: | You can delete your account directly in the app by following these steps. | Bỏ chủ thể người dùng và ý tự thực hiện. | Users can delete their own accounts directly in the app by following these steps. |
| privacy/index.html:314 | Tab Tôi → Cài đặt tài khoản → Thông tin tài khoản → Xóa tài khoản → Chờ thời gian xác nhận → Xác nhận xóa | **Me** tab → **Account Settings** → **Account Information** → **Delete Account** → Wait until confirmation is available → **Confirm Deletion** | Ba nhãn giữa chưa theo cách viết có trong app. Bước chờ chưa nêu rõ chờ một khoảng thời gian. Bước cuối là hành động theo nguồn web. | **Me** tab → **Account settings** → **Account information** → **Delete account** → Wait for the confirmation period to elapse → Confirm deletion |
| privacy/index.html:318 | PTHub ưu tiên cơ chế xóa tài khoản trực tiếp trong ứng dụng để xác thực đúng chủ tài khoản và giảm rủi ro xóa nhầm. Trong trường hợp bạn không thể truy cập tài khoản, đã gỡ ứng dụng hoặc không thể sử dụng luồng xóa trong ứng dụng, bạn có thể liên hệ email hỗ trợ để yêu cầu xóa tài khoản/dữ liệu. PTHub có thể yêu cầu thông tin xác minh bổ sung trước khi xử lý. | PTHub prioritizes in-app account deletion to verify the account owner and reduce the risk of accidental deletion. If you cannot access your account, have uninstalled the app, or cannot use the in-app deletion process, you can email support to request deletion of your account or data. PTHub may ask for additional verification information before processing the request. | Bỏ ý xác thực đúng chủ tài khoản. | PTHub prioritizes in-app account deletion to verify the actual account owner and reduce the risk of accidental deletion. If you cannot access your account, have uninstalled the app, or cannot use the in-app deletion process, you can email support to request deletion of your account or data. PTHub may ask for additional verification information before processing the request. |
| privacy/index.html:325 | • Tài khoản người dùng có thể bị xóa hoặc vô hiệu hóa khỏi hệ thống đăng nhập. | - Your account may be deleted from or disabled in the sign-in system. | “Your account” bỏ danh từ chỉ loại tài khoản “tài khoản người dùng”. | - The user account may be deleted from or disabled in the sign-in system. |
| privacy/index.html:331 | • Hồ sơ HLV, liên kết HLV-học viên, lời mời, thông báo, token thiết bị và dữ liệu liên quan có thể được xử lý theo logic hệ thống. | - Trainer profiles, trainer–client links, invitations, notifications, device tokens, and related data may be handled according to system rules. | Đổi logic hệ thống thành quy tắc. | - Trainer profiles, trainer–client links, invitations, notifications, device tokens, and related data may be processed according to system logic. |
| privacy/index.html:333 | • Bạn có thể mất quyền truy cập vào subscription, dữ liệu lịch sử, chat, hồ sơ, lịch tập và các tính năng liên quan. | - You may lose access to your subscription, historical data, chats, profiles, training schedules, and related features. | Tự giới hạn subscription thành “your subscription”. | - You may lose access to subscriptions, historical data, chats, profiles, training schedules, and related features. |
| privacy/index.html:338 | Một số dữ liệu có thể được giữ lại nếu cần thiết cho: | Some data may be retained where needed for the following purposes or records. | Thêm phân loại “purposes or records”. | Some data may be retained if necessary for the following. |
| privacy/index.html:340 | • Lịch sử tập luyện, tiến trình, workout hoặc dữ liệu học viên đã phát sinh. | - Existing training history, progress, workouts, or client data. | Chuyển “đã phát sinh” lên bổ nghĩa cho toàn bộ danh sách. | - Training history, progress, workouts, or client data that has already been generated. |
| privacy/index.html:342 | • Dữ liệu thuộc về học viên/HLV khác hoặc quan hệ quản lý đã tồn tại. | - Data belonging to other clients or trainers, or existing trainer–client relationships. | Thiếu tính chất quản lý của quan hệ. | - Data belonging to other clients/trainers or existing client management relationships. |
| privacy/index.html:346 | • Lịch sử giao dịch, subscription, hóa đơn, audit log hoặc nghĩa vụ kế toán/pháp lý. | - Transaction history, subscriptions, invoices, audit logs, or accounting or legal obligations. | Tách subscription khỏi ý lịch sử. | - Transaction and subscription history, invoices, audit logs, or accounting or legal obligations. |
| privacy/index.html:352 | PTHub sẽ cố gắng giới hạn dữ liệu giữ lại ở mức cần thiết và xử lý theo chính sách bảo mật. | PTHub will make reasonable efforts to limit retained data to what is necessary and handle it in accordance with the Privacy Policy. | Tự bổ sung tiêu chuẩn “reasonable” cho nỗ lực của PTHub. | PTHub will try to limit retained data to what is necessary and process it in accordance with the Privacy Policy. |
| privacy/index.html:357 | Xóa tài khoản trong PTHub không nhất thiết tự động hủy subscription đã mua qua Apple App Store hoặc Google Play. | Deleting your PTHub account does not necessarily cancel a subscription purchased through the Apple App Store or Google Play. | Bỏ trạng thái “tự động” của việc hủy. | Deleting an account in PTHub does not necessarily result in automatic cancellation of a subscription purchased through the Apple App Store or Google Play. |
| privacy/index.html:359 | Nếu bạn có gói đang tự động gia hạn, bạn cần tự hủy qua tài khoản Apple hoặc Google tương ứng để tránh bị gia hạn/thu phí trong tương lai, trừ khi nền tảng có cơ chế khác được thông báo rõ. | If you have an auto-renewing plan, you need to cancel it through the relevant Apple or Google account to prevent future renewals or charges, unless the platform clearly communicates a different process. | Thiếu ý người dùng tự hủy. Tự xác định nền tảng là bên thông báo. | If you have an auto-renewing plan, you need to cancel it yourself through the corresponding Apple or Google account to avoid future renewals or charges, unless the platform has a different mechanism that is clearly communicated. |
| privacy/index.html:361 | Việc hoàn tiền hoặc hủy thanh toán qua Apple/Google tuân theo chính sách của Apple/Google. | Refunds or payment cancellations through Apple or Google follow the applicable Apple or Google policies. | Tự thêm “applicable” làm điều kiện của chính sách. | Refunds or payment cancellations through Apple or Google follow Apple’s or Google’s policies. |
| privacy/index.html:376 | Nếu bạn có câu hỏi, phản hồi hoặc yêu cầu liên quan đến Điều khoản, Chính sách bảo mật, subscription hoặc dữ liệu cá nhân, vui lòng liên hệ:<br><br>Email: pthub.vn@gmail.com | If you have questions, feedback, or requests about the Terms of Service, Privacy Policy, subscriptions, or personal data, please email [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com). | Gộp đoạn mời liên hệ và dòng email. | If you have questions, feedback, or requests about the Terms, Privacy Policy, subscriptions, or personal data, please contact us.<br><br>Email · [pthub.vn@gmail.com](mailto:pthub.vn@gmail.com) |
| privacy/index.html:380 | © 2026 PTHub. Bản quyền thuộc về PTHub. | © 2026 PTHub. All rights reserved. | Đổi tuyên bố về chủ sở hữu bản quyền thành tuyên bố bảo lưu mọi quyền. | © 2026 PTHub. PTHub owns the copyright. |
| Chưa có trong source | — | EN / VI, English, Tiếng Việt, Website language | Nhãn đề xuất cho công tắc chưa tồn tại trong website hiện tại. | Đã gỡ khỏi phần bản dịch. |
