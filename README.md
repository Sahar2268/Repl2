# Smart Org Chart (React)

چارت سازمانی هوشمند و تعاملی ساخته شده با React, TailwindCSS, Framer Motion, و DnD Kit.

## ویژگی‌ها
- نمایش سلسله‌مراتب سازمانی
- جستجو و هایلایت افراد
- باز/بسته کردن گره‌ها
- جزئیات سمت راست با امکان پیام و چاپ
- خروجی JSON
- Drag & Drop برای تغییر ساختار
- اتصال به Google Sheets (با Google Apps Script)

## راه‌اندازی
```bash
npm install
npm run dev
```
سپس روی [http://localhost:5173](http://localhost:5173) باز کنید.

## اتصال به Google Sheets
کد Google Apps Script:
```javascript
function doGet() {
  var sheet = SpreadsheetApp.openById("SHEET_ID").getActiveSheet();
  var rows = sheet.getDataRange().getValues();
  var headers = rows.shift();
  var data = rows.map(function(row) {
    var obj = {};
    headers.forEach(function(header, i) {
      obj[header] = row[i];
    });
    return obj;
  });
  return ContentService.createTextOutput(JSON.stringify(data))
    .setMimeType(ContentService.MimeType.JSON);
}
```

پس از Deploy به‌عنوان Web App، لینک را در کد React استفاده کنید.
