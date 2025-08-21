# website
windows ec2 lls webhosting  
# 🚀 Hosting a Web Page on IIS (Windows EC2 Instance)

This project shows how to host a custom static webpage using **IIS** on a **Windows Server EC2 instance** in AWS.

---

## ✅ What I Did

1. **Launched an EC2 instance** with Windows Server.
2. **Installed IIS** using:
   - Server Manager → Add Roles and Features → Web Server (IIS)
3. **Replaced default webpage**:
   - Navigated to `C:\inetpub\wwwroot`
   - Replaced `index.html` with custom HTML (see below)
4. **Opened HTTP access**:
   - Added an inbound rule to allow port **80** in the EC2 Security Group
5. **Tested the site** in a browser using the EC2 **public IP**.

---

## 💻 My Custom Webpage

```html
<!DOCTYPE html>
<html>
<head>
  <title>IIS-Task</title>
</head>
<body>
  <p>I am a student at AVIZ Academy, and my name is Venkata Sai.</p>

  <h1>Welcome to "AWS with Avinash Reddy" Trainings. Master your cloud skills.!</h1>
  <p>Delivered Webpage via AWS EC2 Instance</p>
</body>
</html>
