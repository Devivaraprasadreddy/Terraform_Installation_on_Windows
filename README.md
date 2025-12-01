# Terraform_Installation_on_Windows

### 1. Install Terraform on Windows through AMD64 bit

Step - 1 : Go to Official Website for Terraform
```bash
https://developer.hashicorp.com/terraform/install
```

Step - 2 : Select your Operating System in left side and click on AMD 64

Step - 3 : Once Download the file --> Go to File Explorer --> Extract That Download Folder

Step - 4 : Copy the path --> Click on Windows or start button --> search "Edit the System Environment Variables" --> Click on that --> Go to Advanced Section --> Click on Environment Variables --> In User Variables --> Click on "New" --> Give some variable name has "PATH" and Click on Browse "C:\Users\DeviVaraPrasadReddyK\Downloads\terraform_1.14.0_windows_amd64" this path and click on ok and --> Go to System Variables --> click on new and select the "C:\Users\DeviVaraPrasadReddyK\Downloads\terraform_1.14.0_windows_amd64" path and Click on "OK" --> Again "OK" and Again "OK"

Step - 5 : Reopen the Terminal and check the Terraform version
```bash
terraform -v
```

### The Output shows
C:\Users\DeviVaraPrasadReddyK>terraform -v
Terraform v1.14.0
on windows_amd64

