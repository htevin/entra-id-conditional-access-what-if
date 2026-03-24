# 🔐 Entra ID: Conditional Access & What-If Analysis

## 📌 Project Overview
This lab demonstrates the implementation of Microsoft's Zero Trust security model by configuring and testing a Conditional Access policy in Microsoft Entra ID. It highlights the critical enterprise practice of using the "What If" diagnostic tool to safely simulate policy outcomes before enforcing them in a live production environment.

## 🛠️ Skills & Technologies Demonstrated
* **Identity Platform:** Microsoft Entra ID
* **Zero Trust Architecture:** Enforcing strict access controls based on user identity and target applications.
* **Conditional Access Policies:** Creating narrowly scoped policies with explicit Include/Exclude parameters to prevent global administrative lockouts.
* **Risk Simulation (What If Tool):** Running deployment simulations to validate policy logic, verify successful blocks, and ensure no false positives occur on non-targeted applications.

## 📖 Business Scenario
"Wayne Enterprises" requires granular control over which identities can access specific corporate applications. As the acting Identity Administrator, the objective is to create a Conditional Access policy that explicitly blocks a specific task force member (Barry Allen) from accessing a specific cloud app (Microsoft Sway), while explicitly excluding global administrators to prevent accidental tenant lockouts. Before concluding the deployment, the policy logic must be validated using the Entra ID "What If" tool to guarantee standard Office 365 access remains unaffected.

---

## 🚀 Step-by-Step Implementation

### Phase 1: Configure the Conditional Access Policy
Drafted a narrowly scoped policy targeting specific identities and cloud apps, utilizing best practices for administrative exclusions.

1. Navigated to the [Microsoft Entra admin center](https://entra.microsoft.com) and authenticated using Tenant administrator credentials.
2. From the left navigation menu, expanded the **Protection** section and selected **Conditional Access**.
3. Initiated a new policy named **Block Barry Allen from Sway**.
4. Configured the **Assignments** to explicitly target the user, while establishing a failsafe by excluding the Global Administrator account.
   <p>
   <img src="https://imgur.com/zWX4chW.png" height="80%" width="80%"/>
     <img src="https://imgur.com/aYwpu0x.png" height="80%" width="80%"/>
   </p>
5. Configured the **Target resources** by specifying the Microsoft Sway cloud application.
   <p>
   <img src="https://imgur.com/QPmgBDf.png" height="80%" width="80%"/>
   </p>
6. Configured the **Access controls** to **Block access**, set the policy state to **On**, and successfully deployed the policy.
   <p>
   <img src="https://imgur.com/NYGbBVM.png" height="80%" width="80%"/>
   </p>

### Phase 2: Validate Logic Using "What If" Simulation
Utilized the built-in diagnostic tool to simulate sign-in events, proving the policy functions exactly as intended without requiring a disruptive live test.

1. Navigated to the **What If** tool within the Conditional Access menu.
2. Configured the simulation parameters to mimic the targeted user (Barry Allen) attempting to authenticate into the restricted application (Sway).
3. Executed the simulation and validated that the policy successfully evaluated and applied the block control.
   <p>
   <img src="https://imgur.com/YhaKfUh.png" height="80%" width="80%"/>
   </p>

### Phase 3: Prevent False Positives on Production Apps
Ran a secondary diagnostic simulation to ensure the new policy did not inadvertently break standard organizational access.

1. Reset the What If simulation parameters.
2. Maintained the user (Barry Allen) but altered the target application to **Office 365**.
3. Executed the simulation and validated that the block policy safely bypassed the authentication request, confirming zero impact on standard productivity tools.
   <p>
   <img src="https://imgur.com/skRjlWn.png" height="80%" width="80%"/>
   </p>

---
*Disclaimer: This repository is for educational and portfolio demonstration purposes. No actual Kryptonians, Asgardians, or Speedsters were harmed during the making of this lab.*
