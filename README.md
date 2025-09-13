# ASP.NET Core Hello World Deployment – Task 3.1  

This repository contains the solution for **Task 3.1 (Hello World Deployment)** of the Deployment Portfolio.  
The aim was to create a simple **ASP.NET Core MVC “Hello World” web application** and deploy it both **locally** and to the **Azure cloud**.  

This task formed the foundation for later deployment exercises (Currency Converter and Expense Tracker).  

---

## 📌 Environment Setup  

Before starting the project, the environment was configured with the following tools:  

- **Visual Studio 2022 Community Edition**  
  - Installed with the **ASP.NET and Web Development** workload.
  - Build Tools : **Azure Development Build Tools** and **Web Deployment Build Tools**
  - Runtime: **.NET 8.0 (LTS)**.  
  - Features enabled: IIS Express for local testing.  

- **Azure Subscription**  
  - Plan: **Pay-As-You-Go**.  
  - Services: Azure App Service (Windows), Resource Group management.  

This setup ensured that the project could be **built, tested locally, and deployed to Azure App Service**.  

---

## 📂 Repository Structure  

```text
HelloWorldMVC/                      # Main Visual Studio solution folder
│
├── Controllers/                    # MVC controllers
│   └── HomeController.cs           # Returns "Hello World" view
│
├── Views/                          # Razor views
│   └── Home/Index.cshtml           # Displays "Hello world" message
│
├── Properties/launchSettings.json  # Configures localhost HTTPS ports
│
├── Program.cs                      # Entry point for the application
│
└── wwwroot/                        # Static assets (CSS, JS, lib)
```
## 📌 Prerequisites  

- **Visual Studio 2022 Community or higher**  
  - Workload: **ASP.NET and web development**  
  - Runtime: **.NET 8.0 (LTS)** installed  
- **Active Azure Subscription** (Pay-As-You-Go or equivalent)  
- **Web browser** (for testing localhost and deployed app)  

---

## ▶️ How to Build and Run  

### 0. Clone the Repository  

1. Clone this repository:  
   ```bash
   https://github.com/Eshitamjn20/SWE40006_Task3.1.git
   cd esh-webapp-3.1
   ```

### 1. Run Locally  

To verify the project before cloud deployment, the solution was first built and executed on the local machine.  
1. Open the solution in **Visual Studio 2022**.  
2. Build the project (`Ctrl+Shift+B`) in **Release mode**.  
3. Run without debugging (`Ctrl+F5`).  
4. The application launched in the browser and displayed: "Hello world. This is my first attempt deploying to Azure."


---

### 2. Deploy on Azure Portal  

The application was then deployed using the Azure Portal.  
1. Login to the [Azure Portal](https://portal.azure.com).  
2. Navigate to **Create a Resource → Web App**.  
3. Configure the web app with the following settings:  
- **Subscription**: Pay-As-You-Go  
- **Resource Group**: `rg-eshwebapp`  
- **App Name**: `eshwebapp31` → URL: https://eshwebapp31.azurewebsites.net  
- **Runtime Stack**: .NET 8.0 (LTS)  
- **Operating System**: Windows  
- **Region**: Australia East  
- **Pricing Plan**: Free F1  
4. Disable **“Secure unique default hostname”**.  
5. Click **Review + Create → Deploy**.  
6. The app service was pinned to the **Azure Dashboard** for quick access.  

---

### 3. Publish from Visual Studio  

For a more streamlined workflow, the project was also published directly from Visual Studio:  
1. In **Solution Explorer**, right-click the project → **Publish**.  
2. Select **Azure → Azure App Service (Windows)**.  
3. Connect to the existing **Resource Group** and **App Service** (`eshwebapp31`).  
4. Confirm the publish profile (runtime stack, URL, subscription).  
5. Click **Publish**.  
6. Once deployment succeeded, the application was accessible at:  
👉 https://eshwebapp31.azurewebsites.net  

---

## ❌ Common Issues & Fixes  

- **HTTPS Conflict on Localhost**  
- The `launchSettings.json` file contained two HTTPS ports (7159 and 5241).  
- Port 7159 consistently failed, so it was removed and only 5241 was retained.  

- **BadRequest Error on Azure Deployment**  
- Occurred because **“Secure unique default hostname”** was enabled.  
- Resolved by recreating the service with this option disabled.

## ✅ Outcomes

1.Built and tested a Hello World ASP.NET Core MVC app locally
2.Deployed successfully to Azure App Service (Windows)
3.Learned how to manage Azure portal configuration and Visual Studio publish profiles

Validated that the live app was accessible at:
👉 https://eshwebapp31.azurewebsites.net

## 👩‍💻 Author

Eshita Mahajan (104748964)
SWE40006 – Software Deployment and Evolution (Semester II, 2025)



   
