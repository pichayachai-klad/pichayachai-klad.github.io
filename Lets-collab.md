## SSH Lab: ต่อเข้าเซิร์ฟเวอร์เดียวกันจากหลายอุปกรณ์

งานกลุ่ม [ Let's Collab ] ให้สมาชิกทุกคน ssh เข้ามาที่เครื่องเดียวกันพร้อมกัน แล้วตรวจด้วยคำสั่ง `who`

## ภาพรวมระบบ

| รายการ | ค่าที่ใช้ |
|--------|-----------|
| เซิร์ฟเวอร์ | Ubuntu บน WSL2 (ทำงานบน Windows) |
| IP | `192.168.21.106` |
| พอร์ต SSH | `2222` |
| เครือข่าย | Wi-Fi วงเดียวกัน, WSL ใช้โหมด mirrored |
| คำสั่งเชื่อมต่อ | `ssh <user>@192.168.21.106 -p 2222` |

## ผู้ใช้งานที่เชื่อมต่อ

แต่ละคนใช้ชื่อของตัวเองเป็น username และเชื่อมต่อมาจากแอปคนละแบบ

| ผู้ใช้ | เครื่อง/แอป | Terminal | IP ที่ `who` แสดง |
|--------|-------------|----------|---------------------|
| `pichayachai` | macOS, Terminal | pts/2 | 192.168.21.102 |
| `chanon` | iPadOS, WebSSH | pts/4 | 192.168.21.108 |
| `sahasap` | Android, Termius | pts/3 | 192.168.21.116 |

## วิธีที่ทำ

1. ติดตั้ง Ubuntu บน WSL และลง `openssh-server`
2. สร้างผู้ใช้ของแต่ละคนด้วย `adduser` (`pichayachai`, `chanon`, `sahasap`)
3. ตั้ง `networkingMode=mirrored` ใน `.wslconfig` เพื่อให้เครื่องอื่นในวง Wi-Fi มองเห็น WSL
4. เปิดไฟร์วอลล์ของ Windows ให้พอร์ต 2222 รับการเชื่อมต่อขาเข้า
5. เริ่ม `sshd` แล้วให้ทุกคนเชื่อมต่อพร้อมกัน จากนั้นรัน `who` บนเซิร์ฟเวอร์

## ผลการทดสอบ

### ผลลัพธ์ `who` บนเซิร์ฟเวอร์

แสดงผู้ใช้ทั้งสามคนที่เชื่อมต่ออยู่พร้อมกัน พร้อม IP ต้นทางของแต่ละเครื่อง

![ผลลัพธ์ who บนเซิร์ฟเวอร์](imgs/who.png)

### มุมมองจากฝั่งผู้ใช้

**pichayachai** บน macOS (Terminal)

![pichayachai บน macOS](imgs/pichayachai-whoami.png)

**chanon** บน iPadOS (WebSSH)

![chanon บน iPadOS](imgs/chanon-whoami.png)

**sahasap** บน Android (Termius)

![sahasap บน Android](imgs/sahasap-whoami.png)


## สมาชิกกลุ่ม CTUK
 
Pichayachai Kladprom 6630200438 [Github Page](https://pichayachai-klad.github.io/Profile)
Chanon Sirisuk 6630200128 [Github Page](https://chanon-git-hub.github.io/Profile)  
Sahasap Photikham 6630200616 [Github Page](https://salmon645.github.io/Profile)
