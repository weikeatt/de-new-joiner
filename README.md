# New Joiner Laptop Setup Guide

Welcome to the team! Follow these steps to set up your development environment on your laptop.

---

### Step 1: Install Visual Studio Community 2022

1. Download Visual Studio Community 2022 from the official site: [https://visualstudio.microsoft.com/vs/community/](https://visualstudio.microsoft.com/vs/community/)

2. Run the installer and **modify** the installation to include the following workloads:  
   - ASP.NET and web development  
   - Azure development  
   - .NET Multi-platform App UI development  
   - .NET desktop development  

3. Complete the installation and restart your machine if prompted.

---

### Step 2: Install Postman

1. Download Postman from the official website: [https://www.postman.com/](https://www.postman.com/)

2. Install Postman and **sign up using your personal email**.

---

### Step 3: Enable IIS and .NET Framework Features

1. Open **Control Panel** > **Programs** > **Turn Windows features on or off**.
2. Enable the following features:

   - **.NET Framework 3.5 (includes .NET 2.0 and 3.0)**
   - **.NET Framework 4.8 Advanced Services**
     - **ASP.NET 4.8**
     - **WCF Services**
       - **HTTP Activation**
       - **TCP Port Sharing**

   - **Internet Information Services**
     - **Web Management Tools**
       - **IIS Management Console**
       - **IIS Management Scripts and Tools**
       - **IIS Management Service**
       - **IIS 6 Management Compatibility**
         - **IIS Metabase and IIS 6 configuration compatibility**
     - **World Wide Web Services**  
       Ensure all sub-features are selected, including:
       - **Application Development Features**
       - **Common HTTP Features**
       - **Health and Diagnostics**
       - **Performance Features**
       - **Security**

3. Click **OK** and wait for the installation to complete.
4. Restart your machine if prompted.

---

### Step 4: Git Workflow Guidelines

> ✅ **Tip:** Always start your work from the latest stable branch, and keep your feature branches updated to avoid merge conflicts.  
> ❗ **Important:** Never use `git push --force` on shared branches. This can overwrite teammates’ work.

**Branch Naming Convention:**  
Use the format `feature/<short-description>` or `bugfix/<short-description>`  

#### 🧩 Mobile App Workflow
```text
Git changes 
-> git stash 
-> git pull 
-> git stash pop / git stash apply
-> git commit 
-> git push 
-> PR to remote stable branch (master)

```

#### 🧩 Web App Workflow
```text
Git changes 
-> git pull 
-> git commit 
-> git push 
-> PR to remote stable branch (develop/master)

```
---

### Step 5: Debugging in Visual Studio

Use the appropriate debugging method depending on whether the web app is hosted in **IIS Express** (default) or **full IIS**.


#### 🔧 If the Web App is **not hosted in IIS** (uses IIS Express):

1. Run **Visual Studio as Administrator**.
2. Start debugging using **IIS Express** (click the green "Play" button or press `F5`).
3. The web app will launch in your browser at `http://localhost:<port>`.
4. Set a **breakpoint** in your code (e.g. controller method or service).
5. Call the relevant API or route using **Postman** or your browser.
6. Visual Studio should hit the breakpoint.

---

#### 🛠️ If the Web App **is hosted in IIS**:

1. Run **Visual Studio as Administrator**.
2. Open the app in your browser via `http://localhost/your-site`.
3. Set a **breakpoint** in your code.
4. In Visual Studio, go to **`Debug > Attach to Process`**.
5. Look for and select `w3wp.exe` (IIS worker process).
   - If you don’t see it:  
     - Make sure you have visited the site in the browser (to start the app pool).
     - Check **"Show processes from all users"**.
6. Click **Attach**.
7. Refresh the browser or call the API — the breakpoint should hit.

> ✅ **Tip:** If breakpoints aren't hit, make sure your build is in **Debug mode**, and symbols are loaded (`.pdb` files).

---
