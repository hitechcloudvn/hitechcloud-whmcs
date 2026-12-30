<p align="center"><img src="images/banner-vi.png" alt="Máy chủ ảo HiTechCloud cho WHMCS"></p>

# Showcase: Máy chủ ảo HiTechCloud cho WHMCS

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Module WHMCS để bán máy ảo trên hạ tầng cloud dùng OpenStack.

Tải về: [PowerPoint](hitechcloud-whmcs-vi.pptx) · [PDF](hitechcloud-whmcs-vi.pdf)

## Dự định thay thế việc gì

| Trước đây | Với dự án này |
| --- | --- |
| Nhân viên tạo từng máy ảo trong trang quản trị cloud | CreateAccount dựng máy ảo từ flavor, image và network |
| Khách gửi ticket để khởi động lại hoặc mở console | Nút bật, tắt, khởi động lại và console ở trang khách hàng |
| Flavor và image được chép tay vào WHMCS | Add-on tải từ API và tạo configurable options |

## Mã nguồn có những gì

<img src="images/features-vi.png" alt="Vòng đời máy ảo; Truy cập console; Application Credential; Tải tài nguyên; Configurable options; Kiểm tra bản mới">

## Khi tạo một máy ảo

<img src="images/flow-vi.png" alt="Đơn đã thanh toán → Xin token → Tạo máy ảo → Lưu thông tin">

## Các phần nằm ở đâu

| Thành phần | Nhiệm vụ |
| --- | --- |
| modules/servers | Module máy chủ: hitechcloud.php, hook, AJAX, chia sẻ console, template |
| modules/servers/*/lib | HiTechCloudAPI (client OpenStack) và HiTechCloudHelper |
| modules/addons | HiTechCloud Manager, add-on quản trị |
| Documentation.md, docs/bugs | Bản rà soát mã nguồn và ghi chú lỗi đã sửa |

## Nếu bạn muốn phát triển tiếp

1. Đọc phần lỗi đã biết trong README
2. Hoàn tất việc đổi tên trên một WHMCS phát triển
3. Tạo Application Credential và dùng Test Connection

```bash
# WHMCS server settings for this module
Hostname:    cmp.example.com
Username:    <application credential id>
Password:    <application credential secret>
Access Hash: /openstack/14
Secure:      yes

# sign-in URL built from these values
# https://cmp.example.com/openstack/14/v3/auth/tokens
```

## Lỗi đã biết ở phiên bản này

- **Tiền tố hàm lẫn lộn.** Một nửa hàm bắt đầu bằng hitechcloud_, nửa kia bằng hitechloud_, nên WHMCS không tìm thấy đủ hàm
- **Tên thư mục không khớp.** Hai thư mục module có tên khác tệp bên trong, trong khi WHMCS cần hai tên này trùng nhau
- **Hằng số chưa định nghĩa.** Add-on định nghĩa hitechcloud_MODULE_VERSION nhưng đọc HITECHCLOUD_MODULE_VERSION, gây lỗi dừng trên PHP 8

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-whmcs-vi.pdf)
