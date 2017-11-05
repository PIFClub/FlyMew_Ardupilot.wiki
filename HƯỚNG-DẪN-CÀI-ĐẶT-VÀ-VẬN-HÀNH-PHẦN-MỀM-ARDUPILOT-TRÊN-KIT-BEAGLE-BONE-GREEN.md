## **1. Yêu cầu software:**
* Kit beagle bone green hoặc black.
* Thẻ microSD 8GB trở lên.
* Máy tính host cài Hệ điều hành (HĐH) Linux 16.04 trở lên.

## **2. Cài đặt thẻ nhớ Debian cho BBG từ máy host:**
* Tải Debian 9.1 file .IMG link:

`https://debian.beagleboard.org/images/bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz`

* Giải nén file dùng lệnh:

`nxz bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz`

* Kết nối thẻ nhớ với máy tình host bằng USB đọc thẻ hoặc cổng SD của máy dùng lệnh sau để ghi vào thẻ nhớ:

`sudo dd bs=1M if=bone-debian-9.1-iot-armhf-2017-09-21-4gb.img of=/dev/sdX`

(Lưu ý /dev/sdX là tên ứng với với device thẻ nhớ vừa kết nối vào máy tính lsblk để kiểm tra, quá trình ghi diễn ra khoảng 30 phút).
* Sau khi hoàn tất quá trình dùng lệnh sync sau đó lấy thẻ nhớ ra khỏi máy.

### **HD từ HĐH Window:**

* Tải phần mềm Win32DiskImager.

![](https://i.pinimg.com/originals/4a/cc/80/4acc80811946f1159aafc22e38b40732.png)

* Cắm thẻ nhớ vào máy chọn ImageFile là file vừa tải về, chọn device là ổ đĩa thẻ nhớ  Write và đợi khoảng 15p đến thi thông báo success hiện ra.

## **3. Cài đặt Debian 9.1 và cấu hình Realtime Kernel:**
* Kết nối microSD ở bước trên vào khe thẻ nhớ của kit BBG.
* Kết hợp giữ phím USER đồng thời cấp nguồn cho BBG và tiếp tục giữ cho đến khi thấy 4 LED trên kit BBG bắt đầu nháy kiểu nối đuôi thì đang vào mode nạp eMMC.
* Đợi khoảng 20p quá trình nạp eMMC dẽ hoàn tất và kit tự động tắt nguồn. Tiến hành tháo thẻ nhớ và cấp nguồn lại cho kit. Kết nối cổng Ethernet vào kit BBG.
* Lưu ý nếu chạy trực tiếp từ thẻ nhớ thì bỏ qua bước trên, cắm thẻ nhớ vào khe micro SD, kết nối cáp Ethernet và nguồn.
* Từ máy Linux host login vào bảng lệnh Terminal của BBG bằng lệnh pass: temppwd (Thay thế @beaglebone bằng IP của board ví dụ @192.168.6.2 sử dụng software IP Scan)

`ssh debian@ 192.168.6.2`

* Cấu hình WIFI cho beagle board green

`sudo connmanctl`

`enable wifi`

`scan wifi  (Chờ cho hiện lên thông báo scan finished)`

`services (Xem kết quả scan wifi)`

`agent on`

`connect <nhập vào mã tương ứng với wifi ở phần services> `

`quit (Thoát khỏi cấu hình wifi)`

* Tiến hành update board:

`sudo apt update && sudo apt upgrade –y`

* Update software:

`sudo apt install -y bb-cape-overlays cpufrequtils g++ pkg-config gawk git make screen python python-dev python-lxml python-pip`

* Cài thư viện future cho python:

sudo pip install future

* Chỉnh đường dẫn của pkg-config:

`sudo ln -s pkg-config /usr/bin/arm-linux-gnueabihf-pkg-config`

* Cập nhật script:

`cd /opt/scripts && sudo git pull`

* Mở rộng partition:

`sudo /opt/scripts/tools/grow_partition.sh`

* Cài đặt RealTime Kernel.

`sudo /opt/scripts/tools/update_kernel.sh --bone-rt-kernel --lts-4_9`

* Thêm vào cấu hình phần cứng DTB.

`sudo sed -i 's/#dtb=$/dtb=am335x-boneblack-bbbmini.dtb/' /boot/uEnv.txt`

`sudo sed -i 's/#cape_enable=bone_capemgr.enable_partno=/cape_enable=bone_capemgr.enable_partno=BB-ADC/g' /boot/uEnv.txt`

* Chỉnh clock cố định 1GHz.

`sudo sed -i 's/GOVERNOR="ondemand"/GOVERNOR="performance"/g' /etc/init.d/cpufrequtils`

* Khởi động lại BBG bằng lệnh sudo reboot.
* SSH lại vào BBG từ máy host.

`sudo apt-get install build-essential`

* Clone project Ardupilot về máy.

git clone https://github.com/PIFClub/FlyMew_Ardupilot.git

* Đi vào thư mục

`cd ardupilot/Tools/Linux_HAL_Essentials/pru/rangefinderpru`

* Chạy lệnh sudo make install để cài firmware rangefinder.