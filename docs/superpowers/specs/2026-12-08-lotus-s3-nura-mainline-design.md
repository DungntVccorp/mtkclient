# Thiết kế: Nura/postmarketOS headless + kernel mainline 7.0 cho VNPT Lotus S3 LTE (MT6753)

Ngày: 2026-12-08

## Mục đích

Thay Android trên chiếc VNPT Vivas Lotus S3 LTE cũ bằng một bản Linux **nhẹ nhất có thể, không giao diện đồ hoạ**, chạy **kernel mainline 7.0.x** (không dùng kernel 3.18 gốc của hãng). Truy cập bằng shell qua USB.

Người dùng yêu cầu làm theo hai bước: **trước hết chạy một bản chỉ nằm trong RAM** (initramfs, không ghi rootfs) để kiểm tra cơ bản. Chỉ khi bản đó ổn mới cài hệ thống thật lên eMMC.

## Mục tiêu / Không làm / Thất bại nếu

- **Mục tiêu**
  - G1: boot kernel mainline 7.0.x trên máy thật.
  - G2: có shell qua USB, dùng USB network (RNDIS/NCM), trước là telnet ở bước RAM, sau là SSH.
  - G3: kernel thấy eMMC và RAM đúng dung lượng.
  - G4: sau khi kiểm tra xong, cài Nura/pmOS bản console (`ui=none`) lên eMMC, boot thẳng vào Linux và SSH vào được.
- **Không làm**: giao diện đồ hoạ, cảm ứng, âm thanh, modem/4G/nghe gọi, camera, GPU. Wi‑Fi để sau (phần cứng consys MT6753 chưa có driver mainline).
- **Thất bại nếu**: máy brick không cứu được bằng mtkclient; mất phân vùng hiệu chuẩn (nvram, nvdata, proinfo, protect1/2); không còn đường quay lại Android.

## Ràng buộc

- Máy chủ build là Mac Intel, không có Homebrew, Python 3.9. Môi trường Linux lấy từ **Kiri** (lệnh tương thích docker: `kiri run …`). Container phải chạy `--privileged`, vì pmbootstrap cần chroot, loop device và binfmt/qemu-aarch64.
- Bootloader đang **khoá** (`fastboot getvar`: `unlocked: no`, `secure: yes`). LK có menu mở khoá trong fastboot (Vol+). Mở khoá sẽ xoá userdata.
- LK gốc, `max-download-size` 128 MB. Boot image dùng header v0, page 2048, kernel 0x40080000, ramdisk 0x44000000, tags 0x4e000000. Phân vùng boot và recovery mỗi cái 16 MB.
- Không có cổng serial. Nếu boot fail thì gần như không thấy gì, trừ khi có framebuffer hoặc ramoops (xem phần Gỡ lỗi).
- Chưa có port nào cho máy này. Có sẵn gói kernel `linux-postmarketos-mediatek-mt6735` trong pmaports. Nguồn kernel: `gitlab.com/mt6735-mainline/linux`, nhánh `mt6735-stable-7.0.y`.
- Cách chạy mtkclient trên Mac này: `./mtk_venv/bin/python mtk.py <cmd> --vid 0x0e8d --pid 0x2000`, sau đó `adb reboot` để vào preloader. Chi tiết ở memory `mac-env-setup`.

## Hiện trạng

- Đã backup 19 phân vùng nhỏ, GPT, boot1 và boot2 vào `~/Desktop/LotusS3_backup_20261204` (có SHA256SUMS).
- **Chưa backup `system`** (khoảng 2,5 GB), `cache` và `userdata`.
- Từ kernel 3.18 và DTB gốc (`stock_kernel.dtb`):
  - SoC MT6753, 8× Cortex‑A53, PMIC MT6328 (vusb33).
  - USB ở `usb20@11200000`, mmc là `mediatek,mt6753-mmc`.
  - LCM `nt35521` (dự đoán 720×1280).
  - Có sẵn vùng pstore ở `0x43f10000`, giống máy Doogee tham khảo.
- Kernel mainline 7.0.y đã có các node `mt6735.dtsi`: musb + tphy, 3× mmc, i2c, pwrap/MT6328, framebuffer kiểu `simple-framebuffer`, dsi/ovl.
- Hai DTS tham khảo:
  - `mt6735p-doogee-x5pro.dts`: LK gốc, DTB gắn sau kernel, `zimage64,cmdline-override` trong `/chosen`, simple-framebuffer tại địa chỉ LK để lại, chỉ bật cpu0.
  - `mt6737t-samsung-grandpplte.dts`.

## Các hướng đã cân nhắc

1. **A: tự ráp Alpine + kernel 3.18 gốc.** Chắc chắn chạy nhưng kernel cũ. Người dùng không chọn.
2. **B: kernel mainline, đóng gói tay.** Làm lại những gì pmbootstrap đã có sẵn. Loại.
3. **C: pmbootstrap (chạy trong Kiri) + kernel mainline 7.0.x.** ← **Người dùng chọn.** Có công cụ chuẩn, initramfs của pmOS có sẵn USB network và debug shell. Đổi hoặc cập nhật kernel chỉ là đổi gói. Phần khó nhất là tự viết DTS cho Lotus S3.

## Thiết kế

### Bước 0: An toàn (trước khi ghi bất cứ thứ gì)

1. Dùng mtkclient dump thêm `system` (và `cache`) vào thư mục backup, rồi cập nhật SHA256SUMS. Cần khoảng 3 GB trống trên Mac (hiện còn 24 GB).
2. Người dùng xác nhận **không có dữ liệu cần giữ** trong `userdata`, nên không cần dump. Mở khoá sẽ xoá nó.
3. Sạc đầy pin trong Android trước khi bắt đầu, vì mainline chưa có driver sạc (xem phần Pin).
4. Mở khoá bootloader qua menu fastboot của LK. Sau đó xác nhận bằng `fastboot getvar unlocked`.

### Bước 1: Môi trường build

- **Đã kiểm chứng ngày 2026-12-08:** `kiri run --privileged` (image amd64) có `/dev/loop*`. Mount được `binfmt_misc`. Sau khi `apk add qemu-aarch64` và đăng ký binfmt với cờ `F` *ngay trong container*, chroot vào Alpine aarch64 chạy được. Lưu ý:
  - Đăng ký binfmt **không giữ lại** giữa các lần `kiri run`, nên phải đăng ký mỗi lần chạy container hoặc giữ một container chạy lâu dài.
  - Kiri không chạy image arm64, nên luôn dùng image amd64 (`--platform linux/amd64` khi pull).
- Container Kiri chạy Alpine hoặc Debian, `--privileged`, mount một thư mục làm việc bền vững trên Mac (vd `~/nura-work`) để chứa `pmbootstrap work` và pmaports.
- Cài pmbootstrap (pip hoặc git), `pmbootstrap init`: chọn kênh edge, thiết bị mới `vnpt-lotuss3`, `ui=none`.
- Tạo gói thiết bị `device/testing/device-vnpt-lotuss3`:
  - `deviceinfo`: arch aarch64, kiểu boot.img của MTK (header v0, các offset ở trên, append DTB, `deviceinfo_flash_method="fastboot"`, flash kernel vào `boot`).
  - Phụ thuộc `linux-postmarketos-mediatek-mt6735`.
- DTS mới `mt6753-vnpt-lotuss3.dts` dựa theo Doogee X5 Pro:
  - Include `mt6735.dtsi` (không dùng `mt6735m`) và `mt6328.dtsi`.
  - Chỉ bật cpu0.
  - Bật `mmc0` (eMMC 8‑bit), `pwrap`, `usb2` + `usb2phy` (micro‑B, chế độ peripheral).
  - Thêm ramoops tại `0x43f10000` và simple-framebuffer.
  - Đưa DTS vào kernel bằng patch trong APKBUILD của kernel. Kernel dùng bản local, fork từ gói có sẵn.

### Bước 2: Bản chạy trên RAM (cổng kiểm tra của người dùng)

- Build boot.img gồm kernel 7.0.x + DTB gắn sau + **chỉ initramfs của pmOS**. Cmdline có `pmos.debug-shell`: initramfs dừng lại, bật USB network 172.16.42.1 và mở telnet, không tìm rootfs.
- **Flash vào phân vùng `recovery`**, giữ nguyên `boot` Android. Vào Linux bằng tổ hợp phím recovery. Nếu LK cho phép `fastboot boot` thì dùng luôn, không cần flash.
- **Đạt khi:**
  1. Mac thấy card mạng USB mới.
  2. `telnet 172.16.42.1` vào được shell.
  3. `uname -r` cho ra 7.0.x.
  4. `/proc/meminfo` có RAM gần đúng dung lượng thật.
  5. `/dev/mmcblk0` có đủ các phân vùng giống `printgpt`.
  6. Rút cáp, cắm lại vẫn chạy.
- Báo kết quả cho người dùng và **đợi đồng ý** rồi mới sang Bước 3.

### Bước 3: Cài thật

- `pmbootstrap install` với `ui=none`, có openssh, đặt mật khẩu cho user.
- Rootfs đặt vào **`userdata`**, là phân vùng lớn nhất. Kiểm tra kích thước thật bằng `printgpt`, vì `getvar` báo `0x32000000` có vẻ sai. Flash bằng `pmbootstrap flasher flash_rootfs --partition userdata`; ảnh sparse sẽ tự chia nhỏ theo `max-download-size`.
- Flash boot.img vào `boot`. Trả `recovery` về bản gốc từ backup, để còn đường quay lại.
- **Đạt khi:** bật máy là vào thẳng Linux, có thể `ssh user@172.16.42.1`, và khởi động lại vẫn giữ dữ liệu.

### Gỡ lỗi khi boot không ra gì

Làm theo thứ tự:
1. Bật simple-framebuffer với `console=tty0` để log kernel hiện trên màn hình. Cần tìm địa chỉ framebuffer mà LK để lại và stride đúng: thử theo cách Doogee làm, hoặc lấy log LK trong `expdb`.
2. Dùng ramoops/pstore tại `0x43f10000`. Sau khi treo, khởi động lại nóng vào preloader và dùng DA của mtkclient đọc vùng RAM đó. Chưa thử; lưu ý `peek` một số địa chỉ có thể làm treo máy.
3. Kiểm tra `zimage64,cmdline-override` / cmdline: LK gốc chèn `bootopt=64S3,32N2,64N2`.

### Giới hạn công sức với mainline (Claude tự quyết, người dùng có thể sửa)

- Cho kernel mainline tối đa **khoảng 3 buổi làm** để đạt cổng kiểm tra ở Bước 2.
- Nếu không đạt thì **dừng lại báo người dùng**, kèm đề xuất chuyển sang port pmOS dùng kernel gốc 3.18 (cùng gói thiết bị, chỉ đổi gói kernel). Không tự ý chuyển.
- Thứ tự gỡ lỗi như phần trên. Ưu tiên tìm framebuffer trước lần boot đầu tiên, vì đó là cách rẻ nhất để có log.

### Pin (Claude tự quyết)

- Mainline chưa có driver sạc và đo pin cho MT6328, nên coi như **máy dùng từng lúc, không chạy 24/7**.
- Trước mỗi đợt thử, sạc pin bằng Android hoặc chế độ sạc khi tắt máy của LK.
- Ở Bước 2, thêm mục kiểm tra: ghi lại `/sys/class/power_supply` nếu có. Nếu không có thì ghi nhận là chưa hỗ trợ.
- Chạy 24/7 cần driver sạc, nằm ngoài phạm vi.

### Quay lại Android

Dùng mtkclient ghi lại `boot`, `recovery`, `system` (cùng `userdata`/`cache` nếu đã dump) từ thư mục backup.

## Phần để người build tự quyết

- Base image của container, cách cài pmbootstrap, tên thư mục làm việc.
- Chi tiết DTS: địa chỉ/kích thước framebuffer, kích thước RAM (LK sẽ sửa node memory), regulator cho mmc0.
- Giữ initramfs mặc định hay thêm hook, miễn đạt các tiêu chí ở Bước 2.

## Ghi chú cho sau này (ngoài phạm vi)

- Bật thêm CPU (có repo `mt6735-mainline/mt6735-smp-fix`), Wi‑Fi, phím cứng.
- Gửi port lên pmaports/Nura.
