# VPN-Site-to-Site-Connection-Between-AWS-and-Azure
## Overview
This project focuses on building a secure site-to-site VPN tunnel that connects a Virtual Private Cloud (VPC) in AWS with a Virtual Network (VNet) in Microsoft Azure. By doing this, I establish a private communication channel between the two cloud providers, enabling seamless interaction between resources like virtual machines in both environments
Perfect! Here's your README in **detailed paragraph-style**, but organized **step-by-step** for clarity. This version combines clarity with depth — ideal for documentation or LinkedIn posts.

## Project Steps
## 🧱 **AWS Configuration Steps**

### **Step 1: Create a VPC**

Begin by creating a **Virtual Private Cloud (VPC)** in AWS with a CIDR block, for example, `192.16.0.0/16`. This will be the network boundary within AWS that hosts all your resources.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/1d49d5e0-f116-459c-9f73-37ea3391ef4a" />


### **Step 2: Create a Subnet**

Inside the VPC, create a **subnet** such as `192.16.0.0/24`. This is where your EC2 instance will be placed.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/2a2535a7-f899-47af-8655-20926196bc5a" />


### **Step 3: Create an Internet Gateway**

Create an **Internet Gateway** and attach it to the VPC. This is necessary if you need temporary access to the internet for updates or package installations during the setup.
<img width="972" height="171" alt="image" src="https://github.com/user-attachments/assets/892ff8a9-97ec-42dd-bb58-569c6a6a4374" />


### **Step 4: Create a Route Table**

Use the default **Route Table** created with the VPC or create a new one. Associate this route table with your subnet to control traffic flow.
<img width="890" height="501" alt="image" src="https://github.com/user-attachments/assets/f65671f1-40c8-41af-9852-b2aa46b1747e" />


### **Step 5: Configure the Security Group**

Modify the default **Security Group** or create a new one. Add an **inbound rule** to allow traffic such as ICMP (ping) or SSH, depending on your needs.
<img width="1041" height="586" alt="image" src="https://github.com/user-attachments/assets/12a4b5b4-bd99-4610-843f-b9e57dd96ef9" />
<img width="1031" height="580" alt="image" src="https://github.com/user-attachments/assets/28ddf9ea-b194-4ae3-a055-9fb32f839d51" />

### **Step 6: Launch an EC2 Instance**

Create an **EC2 instance** using the previously created subnet and security group. This will later be used to test the VPN tunnel from AWS to Azure.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/7abfb3a1-27a1-4159-b71c-5867fe14ce3f" />


### **Step 7: Create a Virtual Private Gateway (VPG)**

Create a **Virtual Private Gateway**, which serves as the VPN endpoint on the AWS side. Attach it to the VPC.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/e10541c3-351d-4ca2-8e66-a77c86e8c9f0" />


---

## ☁️ **Azure Configuration Steps**

### **Step 8: Create a Virtual Network (VNet)**

Create a **VNet** in Azure with CIDR `172.10.0.0/16`. This serves as Azure’s private network.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/1abfaa85-3e36-471d-ae8b-2d5bc46fe65b" />


### **Step 9: Create Subnets**

Within the VNet, create:

* A **Gateway Subnet** (e.g., `172.10.5.0/27`) — this is mandatory for Azure VPN Gateway.
* <img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/048c4271-e373-4a25-960d-ac123384f2e9" />

* A **general-purpose subnet** (e.g., `172.10.1.0/24`) — used for hosting the virtual machine.
* <img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/9ff6f8a9-77f6-4de9-8c24-5292c6beefba" />


### **Step 10: Launch a Virtual Machine**

Create a **Virtual Machine** inside the general subnet. This will be used for ping testing from the Azure side.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/cd8c55c6-0797-459e-9840-a10ea2e4a7b9" />


### **Step 11: Create a Virtual Network Gateway (VNG)**

Set up a **Virtual Network Gateway** in Azure. This acts as Azure’s VPN endpoint, similar to AWS's Virtual Private Gateway.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/49fca6ab-ce7e-4b28-be51-b7cdfd2e5398" />

---

## 🔗 **Connecting AWS and Azure – VPN Setup**

### **Step 12: Create a Customer Gateway in AWS**

In AWS, create a **Customer Gateway** using the **public IP address** of the Azure Virtual Network Gateway. This connects AWS to Azure.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/fc44e7a0-f5e2-48c2-b2a1-953912ad94b8" />
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/c1c88cda-b9f9-4833-b007-d563314a03b2" />



### **Step 13: Create a VPN Connection in AWS**

Create a **VPN Connection** in AWS and associate it with the Customer Gateway and AWS’s VPG. Choose **Cisco format** when downloading the configuration file, as it is widely compatible.
<img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/8051c68a-3d1e-4505-aa85-622a676acf1e" />


### **Step 14: Update AWS Route Table**

Go back to the **Route Table** in AWS and add a new route:

* Destination: Azure's VNet (`172.10.0.0/16`)
* Target: AWS Virtual Private Gateway

### **Step 15: Create Local Network Gateway in Azure**

Create a **Local Network Gateway** in Azure, and input:
<img width="641" height="361" alt="image" src="https://github.com/user-attachments/assets/41f5d718-8200-4b3d-a7a1-48d6d84074c5" />


* AWS’s public IPs (from VPN config file)
* AWS VPC CIDR range (`192.16.0.0/16`)

### **Step 16: Create VPN Connections in Azure**

Set up **two IPsec connections** from Azure:
<img width="761" height="390" alt="image" src="https://github.com/user-attachments/assets/4a3253a9-7ed2-444e-971b-509ac0d53d18" />


* Each tunnel corresponds to one of AWS’s VPN endpoints
* Connect them to Azure's VNG using the Local Network Gateway

---

## ✅ **Validation**

Once both connections are up, test the site-to-site VPN tunnel:

* From **AWS EC2 instance**, run:

  ```bash
  ping 192.168.1.4  # Azure VM private IP
  <img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/f4e5097a-2bd6-46ab-a10a-f6570dd814fe" />

  ```

* From **Azure VM**, run:

  ```bash
  ping 10.1.1.106  # AWS EC2 private IP
  <img width="972" height="547" alt="image" src="https://github.com/user-attachments/assets/2f2e82b8-ac48-4120-840c-879cf8e9a84e" />

  ```

Successful replies mean your VPN tunnel is functioning as expected.

---

##✅ Conclusion
Setting up a site-to-site VPN connection between AWS and Azure demonstrates a practical implementation of hybrid cloud networking. By enabling secure communication between two separate cloud environments, this solution allows enterprises to extend their infrastructure across platforms while maintaining privacy, control, and scalability. Whether it's for redundancy, cost optimization, or phased migration, this architecture empowers teams to operate efficiently in a multi-cloud strategy. Successfully testing connectivity through private IP addresses confirms the integrity of the VPN tunnel and ensures that both networks are fully integrated. This project reflects a foundational skill for any cloud or DevOps engineer working in today’s diverse infrastructure environments.

--
