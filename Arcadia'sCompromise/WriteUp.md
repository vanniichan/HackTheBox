![image](https://hackmd.io/_uploads/HyhC5TCnzg.png)
Arcadia Interactive là một doanh nghiệp cỡ trung hỗ trợ quản trị từ xa các máy trạm nội bộ thông qua RDP. Vào một buổi tối muộn, SOC của Arcadia đã phát hiện ra hoạt động đáng ngờ từ một máy chủ nội bộ và các kiểu đăng nhập bất thường. Bạn đã được mời làm digital forensics investigator để phân tích và trả lời các câu hỏi điều tra
# Arcadia'sCompromise
## Sherlock info
Name |Arcadia'sCompromise
|-|-|
Difficulty| Hard
Category | DFIR|
## Note from Scenario
Attacker tìm ra port rdp 17290, rồi brute-force thẳng. Sau khi vào được, attacker không múa lâu: tải ngay Mimikatz để dump credential RDP đã lưu sẵn của tài khoản đặc quyền tới một máy khác. Trước khi di chuyển tiếp, attacker tạo user tại nhóm administrator làm persistent. Nhờ có RDP Bitmap Cache ta thấy một ít giấu vết mà attacker đã làm bên thiết bị khác
## Artifacts
Arrtifact bao gồm:
- KAPE Triage
![image](https://hackmd.io/_uploads/S1zj36CnGx.png)

## Tools use
- Chatgpt
- Event Viewer
- PECmd
- secretdump.py
- bmc-tools
- SrumECmd
- chainsaw
- mimikatz

>### Comment
> Bài này có attack chain rõ ràng, không tinh vi, dễ dàng phát hiện các hành động tiếp theo

# Question
1. As part of an enforced configuration change, the administrator changed the default RDP port. What port number was bound to the RDP service? Submit 2. What is the name of the Windows Firewall rule that allowed external access to this RDP service?
3. What is the external IP address of the attacker who attempted to access the system via RDP?
4. What is the name of the workstation from which the attack originated? 
5. How many failed RDP authentication attempts were recorded before the attacker successfully logged in?
6. When did the attacker successfully authenticate to the system via RDP? 
7. The Attacker dropped a file and ran it on the system after gaining access. What is the full path of the file?
8. When was the malicious file executed for the first time?
9. What is the full command used to dump stored credentials while evading in-memory protections on the endpoint?
10. How many network resources, in Kilobytes, were consumed when receiving the remote credential dumping command for credential dumping while evading defenses in memory from the attacker's server?
11. What is the MITRE sub-technique ID of the action the attacker took in the previous question?
12. For compliance and legal purposes, we need to identify the password in use at the time of the incident. What is the password of the compromised user account?
13. The compromised server acted as a central command center for Arcadia's network. Please list the credentials that the attacker stole from a privileged account, so the impact of data theft may be minimized. 
14. When did the attacker set up the backdoor account for persistence? 
15. When was the compromised workstation seen connecting to another system in the network and starting a session?
16. What is the hostname of the second compromised system?
17. What are the contents found on notepad by the attacker upon accessing the second system?
18. How long did the attacker's RDP session remain active on the first compromised system in seconds?
# Analysis
Cổng mặc định của RDP được lưu trong Registry. Khi quản trị viên thay đổi, giá trị này sẽ được cập nhật tại:
```
\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp
```
![image](https://hackmd.io/_uploads/ryU8ig53Mg.png)

Cấu hình và rule của Windows Firewall được lưu trữ trong các file Registry hive của hệ thống. Trong file SYSTEM, các rule được quản lý tại nhánh:
```
Services\SharedAccess\Parameters\FirewallPolicy\FirewallRules\
```
![image](https://hackmd.io/_uploads/ryCQCx9nGe.png)
Lọc theo `LPort=17290`, ta thấy `Action=Allow`, `Dir=In`, value có tên `RDP_Rock$`, cho phép TCP inbound tới port 17290 từ mọi địa chỉ, mọi profile mạng

Chạy chainsaw để phân tích:
```
C:\Users\DELL\Desktop\chainsaw>chainsaw_x86_64-pc-windows-msvc.exe hunt -s .\sigma -r .\rules --mapping ./mappings/sigma-event-logs-all.yml "C:\Users\DELL\Desktop\ArcadiasCompromise\C\Windows\System32\winevt" -o a.chainsaw
```
Kết quả hunt bật lên một chuỗi lớn Event ID 4625 đến từ cùng một nguồn
![image](https://hackmd.io/_uploads/HkO-fgqhGe.png)
Kèm theo 1 Event ID 4624 ngay sau đó
![image](https://hackmd.io/_uploads/ry1lIxchzl.png)

Workstation name là `SH4D0W`
![image](https://hackmd.io/_uploads/Syy_VWchMg.png)

Vì tấn công thành công vào lúc `2026-01-10 15:54:21`, đây sẽ là pivot time để ta trace các hành vi đằng sau

Để tìm được file được drop, ta sẽ tìm trong các log chứa command thực thi. Tuy nhiên check `4688` và Powershell đều không có, còn 1 nơi là `ConsoleHost_history.txt`
![image](https://hackmd.io/_uploads/HJDzez5hfx.png)
Attacker đang thực hiện tải mã độc về, dựa vào các lệnh mà attacker chạy, đây là dấu hiệu điển hình của mã độc mimikatz khi đang thực hiện:
- Dump `lsass.exe` trong RAM để ăn cắp credential
- Lợi dụng Windows Credential Manager để lấy credential được lưu trữ dài hạn trên hệ thống

Việc lợi dụng Windows Credential Manager nằm trong sub-technique ăn cắp **Credentials from Password Stores**
![image](https://hackmd.io/_uploads/rkD3pw5hfl.png)

Sử dụng y như powershell, chạy lệnh ta sẽ thấy full path là ở `C:\Users\schem\appdata\local\temp`
![image](https://hackmd.io/_uploads/SJr5bG52Gg.png)

File được tải về được đặt là `Loader.exe`, do đó full path sẽ là `C:\Users\schem\appdata\local\temp\loader.exe`

Để xem thời gian mã độc được chạy, ta có thể lấy thông tin từ Prefetch
![image](https://hackmd.io/_uploads/HkNIow9nzg.png)
Từ kết quả, ta thấy nó chạy 3 lần và lần đầu tiên vào lúc `2026-01-10 15:59:36`

Để biết được lượng tài nguyên bị tiêu thụ, từ đó có thể dự đoán, phát hiện được ứng dụng nào đang làm gì độc hại, ta dùng `SRUDB.dat`
```
SrumECmd.exe -f "C:\Users\DELL\Desktop\ArcadiasCompromise\C\Windows\System32\SRU\SRUDB.dat" -r "C:\Users\DELL\Desktop\ArcadiasCompromise\C\Windows\System32\config\SOFTWARE" --csv "C:\Users\DELL\Desktop\ArcadiasCompromise\C\Windows\System32\SRU"
```
Kết quả của 3 lần chạy mã độc:
![image](https://hackmd.io/_uploads/rJOxBu5hzl.png)
> SRUM chỉ lưu một bản ghi tổng hợp theo giờ cho mỗi ứng dụng, nên cả 3 lần chạy đều rơi trong cùng khung giờ SRUM sẽ được cộng dồn vào lần cuối

Để biết pass tài khoản bị xâm phạm, ta sẽ sử dụng `secretdump.py`
![image](https://hackmd.io/_uploads/Hy35-d5hGg.png)
Vì attacker có thể xâm phạm ngay và luôn nên khả năng cao pass này rất yếu
![image](https://hackmd.io/_uploads/HJjkGd92fl.png)

Tại `ConsoleHost_history.txt` ta thấy attacker đã chạy lệnh `vault::cred /patch`. Mọi dữ liệu trong Windows Credential Manager/Vault đều được mã hoá bằng DPAPI. Đây là cơ chế bảo vệ bắt buộc của hệ điều hành cho loại dữ liệu này. Sử dụng mimikatz decrypt
![image](https://hackmd.io/_uploads/HkAaA7Jpzg.png)
```
mimikatz # dpapi::masterkey /in:"C:\Users\DELL\Desktop\ArcadiasCompromise\C\Users\schem\AppData\Roaming\Microsoft\Protect\S-1-5-21-1647212120-100202105-1951300903-1001\1f1164ab-25f5-4f77-923d-5c41b270219d" /sid:S-1-5-21-1647212120-100202105-1951300903-1001 /password:arcadesarefun1 /protected
```
![image](https://hackmd.io/_uploads/H1rmF7kpGx.png)
> Windows tạo masterkey mới trong một số trường hợp: lần đầu tạo profile, đổi mật khẩu, một số sự kiện update hệ thống, hoặc theo chu kỳ tự động. Mỗi masterkey được mã hoá bằng key derive từ mật khẩu đang có hiệu lực tại đúng thời điểm masterkey đó được tạo/ghi lại. Nếu `1f1164ab...` là masterkey cũ hơn được tạo từ trước khi mật khẩu được đổi thành `arcadesarefun1` thì không có cách nào dùng mật khẩu hiện tại để mở nó, vì bản thân Windows cũng không mở được (nó sẽ tự tạo masterkey mới thay vì dùng lại cái cũ)

Thử lần lượt và được `<GUID>` đúng là `20ff648d-6f0e-4e7d-8e21-e03f60c70bcc`
![image](https://hackmd.io/_uploads/Bk1MFQyazx.png)
Tiếp tục thử lần lượt tại Credential
![image](https://hackmd.io/_uploads/BkVxy4ypGl.png)
```
mimikatz # dpapi::cred /in:"C:\Users\DELL\Desktop\ArcadiasCompromise\C\Users\schem\AppData\Local\Microsoft\Credentials\CE1A25537887B7322B8A8E9280A1E8B7" /masterkey:05e0411294282ec82794a71737d7ba58704838a62e011363a5393e4555643b14fe7b39a7946a4a00a4343a6deaf472a69f646f8e47ab85314fad290ced530293
```
![image](https://hackmd.io/_uploads/BJZSpQ1pfx.png)

Attacker đã tạo ra user `IT_Support` sau đó add vào group Adminstrator nhằm tạo persistent
![image](https://hackmd.io/_uploads/S1GEqd3hfg.png)
Khi tạo user thành công, log sẽ xuất hiện event id `4720`. Vào lúc `2026-01-10 16:03:27` tài khoản `IT_Support` đã được tạo thành công
![image](https://hackmd.io/_uploads/SyoziOnnzg.png)

Log client-side `Microsoft-Windows-TerminalServices-RDPClient/Operational` trên máy `SCHEMATICS` (vì giờ attacker dùng chính máy nạn nhân qua phiên RDP đã chiếm để RDP tiếp sang máy khác bằng credential vừa lấy ở Task 13) ghi nhận một kết nối outbound RDP mới thành công vào lúc `2026-01-10 16:04:50`
![image](https://hackmd.io/_uploads/ryXt6O33fg.png)

Lấy trực tiếp từ trường đích (target server) trong RDPClient log và từ chính credential Vault ở Task 13 (`Domain:target=TERMSRV/ARCADIA-WS02`)

RDP Bitmap Cache phía client (`mstsc.exe`) lưu lại từng ô ảnh (tile) 64×64px của nội dung đã hiển thị trên màn hình remote , kể cả khi phiên đã đóng. Ta sẽ sử dụng file cache mà process này có để điều tra về việc sử dụng file cho phiên từ xa đó
![image](https://hackmd.io/_uploads/HJ8COK3hGg.png)
![image](https://hackmd.io/_uploads/HkLBFK3nfl.png)
```
python bmc-tools.py -s Cache0000.bin -d a/
 ```
![image](https://hackmd.io/_uploads/Sy6W5Y22Gl.png)
Vào folder ouput, khi kéo nhỏ list file và kéo xuống dưới, ta sẽ thấy process notepad đang được mở với dòng chữ `RDP_Dpapi_Investigation!`
![image](https://hackmd.io/_uploads/rJB9nKnhGe.png)
Dựa vào output của chainsaw, phiên được duy trì trong khoảng 672 giây
![image](https://hackmd.io/_uploads/SyJCfFnnMe.png)

––––––––––––––––––––– Kết thúc Sherlock! –––––––––––––––––––––
![image](https://hackmd.io/_uploads/BknQjRAnzg.png)
