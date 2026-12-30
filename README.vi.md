<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Máy chủ ảo HiTechCloud cho WHMCS: Module WHMCS để bán máy ảo trên hạ tầng cloud dùng OpenStack"></p>

# Máy chủ ảo HiTechCloud cho WHMCS

[English](README.md) · **Tiếng Việt**

Kho này gồm một module máy chủ WHMCS và một add-on quản trị để bán lại máy ảo HiTechCloud. Module đăng nhập OpenStack bằng Application Credential rồi tạo và điều khiển máy ảo của từng dịch vụ. Mã nguồn ở nhánh main đang đổi tên dở dang và chưa chạy được như hiện trạng; hãy đọc phần lỗi đã biết trước khi cài.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-whmcs-vi.pptx), [PDF](docs/presentation/hitechcloud-whmcs-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Mã nguồn có những gì: Vòng đời máy ảo; Truy cập console; Application Credential; Tải tài nguyên; Configurable options; Kiểm tra bản mới"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Đơn đã thanh toán → Xin token → Tạo máy ảo → Lưu thông tin"></p>

> [!WARNING]
> Module chưa chạy được nếu lấy nguyên trạng từ nhánh `main`. Hãy đọc [Lỗi đã biết](#lỗi-đã-biết) trước.

## Lỗi đã biết

Các lỗi sau được tìm thấy khi đọc mã nguồn phiên bản 3.44:

1. **Tiền tố hàm khác nhau.** Trong `hitechcloud.php` của module máy chủ, các hàm `MetaData`, `ConfigOptions`, `TestConnection`, `CreateAccount` và các hàm tải tài nguyên có tên `hitechcloud_*`. Các hàm `SuspendAccount`, `UnsuspendAccount`, `TerminateAccount`, `ChangePackage`, `ClientArea` và các nút quản trị, khách hàng lại có tên `hitechloud_*`. WHMCS chỉ gọi hàm theo một tiền tố.
2. **Tên thư mục không khớp.** WHMCS nạp `modules/servers/<tên>/<tên>.php`. Tệp ở đây là `hitechcloud.php` và `hitechcloud_admin.php`, nhưng thư mục chứa chúng lại mang tên khác.
3. **Hằng số chưa định nghĩa.** `hitechcloud_admin.php` định nghĩa `hitechcloud_MODULE_VERSION` rồi lại dùng `HITECHCLOUD_MODULE_VERSION`. Hằng số PHP phân biệt hoa thường nên add-on dừng vì lỗi trên PHP 8.

Phần dưới đây mô tả cách module được thiết kế để hoạt động sau khi sửa các lỗi trên.

## Yêu cầu

- WHMCS 8.0 trở lên, PHP 7.4 trở lên có cURL
- Tài khoản trên nền tảng cloud, có quyền dùng API và một Application Credential

## Cấu hình máy chủ

Trong WHMCS mở **Setup > Products/Services > Servers** và thêm máy chủ:

| Trường | Giá trị |
| --- | --- |
| Hostname | Hostname của nền tảng cloud, ví dụ `cmp.example.com` |
| Username | ID của Application Credential |
| Password | Secret của Application Credential |
| Access Hash | Đường dẫn dự án, ví dụ `/openstack/14` |
| Secure | Bật |

Để tạo credential, đăng nhập nền tảng cloud, mở dự án, vào **Identity > Application Credentials** và tạo mới với các quyền cần thiết. Sau đó bấm **Test Connection** trong WHMCS.

## Cấu hình sản phẩm

Ở tab **Module Settings**, chọn flavor, image, network và security group. Tiếp theo tạo ba custom field. Tên phân biệt hoa thường và cả ba nên để chế độ chỉ quản trị viên thấy:

| Tên trường | Kiểu | Lưu gì |
| --- | --- | --- |
| `VM ID` | Text box | UUID của máy chủ OpenStack |
| `Public IPv4` | Text box | Địa chỉ IPv4 công khai |
| `Public IPv6` | Text box | Địa chỉ IPv6 công khai |

## HiTechCloud Manager

Add-on ở **Addons > HiTechCloud Manager** tải image và flavor từ API, đặt giá, tạo nhóm configurable options và kiểm tra bản cập nhật. Bản cập nhật được tải từ GitHub releases.

## API client

`HiTechCloudAPI` chia hàm theo nhóm:

| Nhóm | Hàm |
| --- | --- |
| Máy chủ | `createServer`, `getServer`, `deleteServer`, `startServer`, `stopServer`, `rebootServer`, `suspendServer`, `resumeServer`, `shelveServer`, `unshelveServer`, `rebuildServer`, `changePassword` |
| Đổi cấu hình | `resizeServer`, `confirmResize`, `revertResize`, `waitForServerStatus` |
| Console | `getConsoleUrl`, `getConsoleOutput` |
| Mạng | `listNetworks`, `listExternalNetworks`, `listSecurityGroups`, `assignFloatingIP`, `releaseFloatingIP`, `listServerPorts`, `deletePort` |
| Image, flavor | `listImages`, `getImage`, `listFlavors`, `getFlavor` |
| Volume | `listVolumeTypes`, `createBootVolume`, `getVolume`, `getServerVolumes`, `extendVolume`, `deleteVolume` |

## Xử lý sự cố

- **HTTP 405.** Access Hash thiếu đường dẫn dự án. URL đăng nhập phải có dạng `https://cmp.example.com/openstack/14/v3/auth/tokens`.
- **Đăng nhập thất bại.** Kiểm tra ID, secret, quyền của credential và đường dẫn dự án.
- **Không tải được tài nguyên.** Thử kết nối máy chủ trước, sau đó đọc module log của WHMCS.

## Tài liệu khác

[Documentation.md](Documentation.md) là bản rà soát mã nguồn chi tiết. [docs/bugs](docs/bugs/client-area-actions-not-working.md) mô tả một lỗi ở trang khách hàng đã sửa.

## Đóng góp và giấy phép

Tạo nhánh, sửa đổi rồi mở pull request. Dự án dùng giấy phép MIT, xem [LICENSE](LICENSE). Báo lỗi tại [GitHub issues](https://github.com/hitechcloudvn/hitechcloud-whmcs/issues).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
