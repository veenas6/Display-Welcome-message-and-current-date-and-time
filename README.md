# 🌐 PHP Program – Display Current Date and Time

---

## 📌 Program Description

This PHP program displays the **current date and time** dynamically on a web page.
It uses PHP’s built-in **date()** function along with timezone configuration to show accurate local time.

The webpage is styled using basic HTML and CSS for a clean and centered layout.

---

## ⚙️ Technologies Used

* **Language:** PHP
* **Frontend:** HTML + CSS
* **Server:** Apache / XAMPP / WAMP
* **Timezone:** Asia/Kolkata (IST)

---

## 🧠 Working Principle

### 1️⃣ Set Timezone

```php
date_default_timezone_set("Asia/kolkata");
```

* Ensures the program displays **Indian Standard Time (IST)**.

---

### 2️⃣ Display Date & Time

```php
echo date("d-m-Y H:i:s");
```

Format Meaning:

| Format | Description           |
| ------ | --------------------- |
| d      | Day                   |
| m      | Month                 |
| Y      | Year                  |
| H      | Hour (24-hour format) |
| i      | Minutes               |
| s      | Seconds               |

---

### 3️⃣ Web Page Design

* Text aligned at center
* Simple background color
* Clean font styling using CSS

---

## 💻 Program Code

```php
<?php 
date_default_timezone_set("Asia/kolkata");
?>

<html>
<body style="text-align:center; font-family:Arial; background:#f2f2f2;">
<br><br>

<h2>Welcome</h2>

<br>
Current Date and Time :
<b><?php echo date("d-m-Y H:i:s"); ?></b>

</body>
</html>
```

---

## ▶️ How to Run the Program

### Step 1: Install Server

Install **XAMPP** or **WAMP**.

### Step 2: Save File

Save as:

```
datetime.php
```

### Step 3: Place File

Move file into:

```
htdocs (XAMPP)
```

### Step 4: Run in Browser

```
http://localhost/datetime.php
```

---

## ✅ Sample Output

```
Welcome

Current Date and Time :
08-04-2026 15:42:10
```

---

## 🎯 Learning Outcomes

✔ Understanding PHP basics
✔ Using date and time functions
✔ Timezone configuration in PHP
✔ Embedding PHP inside HTML
✔ Creating dynamic web pages

---

## 🚀 Features

✨ Real-time date & time display
✨ IST timezone support
✨ Simple and readable design
✨ Beginner-friendly PHP program

---

## 📖 Conclusion

This program demonstrates how PHP can be used to generate **dynamic content** on web pages. By setting the timezone and using the `date()` function, the system displays accurate current date and time automatically.

---
