# ASP.NET Core Hello World Deployment – Task 3.1  

This repository contains the solution for **Task 3.1 (Hello World Deployment)** of the Deployment Portfolio.  
The aim was to create a simple **ASP.NET Core MVC “Hello World” web application** and deploy it both **locally** and to the **Azure cloud**.  

This task formed the foundation for later deployment exercises (Currency Converter and Expense Tracker).  

---

## 📌 Environment Setup  

Before starting the project, the environment was configured with the following tools:  

- **Visual Studio 2022 Community Edition**  
  - Installed with the **ASP.NET and Web Development** workload.  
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
   git clone https://github.com/<your-username>/esh-webapp-3.1.git
   cd esh-webapp-3.1
   ```
   
