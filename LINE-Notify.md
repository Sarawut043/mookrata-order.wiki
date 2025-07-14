---

## 📲 `LINE-Notify`

```markdown
# 📲 การตั้งค่า LINE Notify

ระบบสามารถแจ้งเตือนออเดอร์ใหม่ไปยัง LINE เจ้าของร้านได้โดยใช้ [LINE Notify](https://notify-bot.line.me/th/)

### 🔧 ขั้นตอน
1. ไปที่ [LINE Notify](https://notify-bot.line.me/th/)
2. เข้าสู่ระบบ แล้วไปที่ “หน้าของฉัน”
3. กด “ออก Token”
4. ตั้งชื่อ Token เช่น "แจ้งเตือนหมูกระทะ"
5. เลือกส่งเข้า "กลุ่ม" หรือ "ตัวเอง"
6. คัดลอก Token ที่ได้

### 🔑 นำไปใส่ใน `checkout.php`
```php
$line_token = "YOUR_LINE_TOKEN_HERE";
send_line_notify($message, $line_token);