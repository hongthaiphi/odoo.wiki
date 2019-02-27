1. Cài Odoo (11 hoặc 12) 

2. Cài module gantt base 

[bản 11](https://github.com/hongthaiphi/backup/raw/master/ba_web_gantt-11.0.0.4.zip)

[bản 12 ](https://github.com/hongthaiphi/backup/raw/master/ba_web_gantt-12.0.0.4.zip)

3. Tạo bảng project_link trong DB với 4 trường id, source, target, type đều là kiểu int

4. Chạy [server-full.py](https://github.com/hongthaiphi/backup/raw/master/server-full.py), tạo ra API ở đường dẫn http://domain:6543

5. tạo soft_link của thư mục dhtml vào thư mục root của webserver 

[dhtml](https://github.com/hongthaiphi/backup/raw/master/gantt.zip)

6. Sửa code gantt_renderer

(hoặc cài modlue [gantt_test](https://github.com/hongthaiphi/backup/raw/master/gantt_test.zip) ) 