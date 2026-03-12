Terraform is an infrastructure as code tool. Using HCL, developers can provision, update and destroy components.

Before running any commands, Terraform must be initialized.
```
terraform init
```
These commands can be used for setting up infrastructure:
```
terraform plan -out=FILENAME.tfplan
terraform apply FILENAME.tfplan
```
This command can be used for destroying infrastructure.
```
terraform destroy
```