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

### Step 2: Install GitHub Desktop / Git

1. Download GitHub Desktop from the official website: [https://desktop.github.com/download/](https://desktop.github.com/download/)

2. Alternately, if you're more familiar with Git, download Git from the official website: [https://git-scm.com/downloads](https://git-scm.com/downloads).

3. Install GitHub Desktop / Git or both.

---

### Step 3: Setup myTNB Mobile Application Codebase

1. Clone the ADO repository in your laptop's local folder. 
    > ❗ **Important: Do not clone in folders that are backed up by OneDrive.**    
    > ✅ **Tip:** If PAT is requested, generate Git Credential in ADO. Store your Git Credential securely (**do not save it in your Teams chat**, as messages there are cleared after a month). Then, paste the password into the required field.

2. In VS2022, go to File > Open > Project / Solution, navigate to the folder where you cloned the repository, and open the `.sln` file.

3. Go to Tools > NuGet Package Manager > Package Manager Settings > Package Sources, and click "+" button.

4. Set the following properties to the newly added source:
    - Name: Nuget Package Source
    - Source: https://pkgs.dev.azure.com/xamarin/public/_packaging/maui-nativelibraryinterop/nuget/v3/index.json

5. After updating, click "Update" button and restart the Visual Studio.

6. Run VS2022 as Administrator and open the `.sln` file.

7. Clean the solution follow the steps below.
    > 🧹 **Steps to Clean Solution:**  
    > **i.** In VS2022, go to Build > Clean Solution.  
    > **ii.** In File Explorer, navigate to your cloned repo, go to **myTNB** folder.   
    > **iii.** Delete the **bin** and **obj** folders.  
    > **iv.** Go back to VS2022, in Solution Explorer, right click **Solution 'myTNB' (3 of 3 projects)**, click **Restore NuGet Packages**.   
    > **v.** Right click **MyDID.Binding.Android**, click **Rebuild**

8. Go to Build > Rebuild Solution to test if the solution can be built successfully.
    > ✅ **Tips:** 
    > - To resolve error **"xcodebuild is not currently supported on this platform. Please build this project on a macOS machine."**, right click **MyDID.Binding.IOS**, click **Unload Project** and clean solution.
    > - To resolve error with **"System.NullReferenceException: Object reference not set to an instance of an object. "**, right click **MyDID.Binding.Android**, click **Rebuild** and start build solution.

---

### Step 4: Install Postman

1. Download Postman from the official website: [https://www.postman.com/](https://www.postman.com/)

2. Install Postman and **sign up using your personal email**.

---

### Step 5: Enable IIS and .NET Framework Features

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

### Step 6: Git Workflow Guidelines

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

### Step 7: Debugging in Visual Studio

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
