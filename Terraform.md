# Common Commands 
| Command | Desc. |
|---------|-------|
`terraform init` | Initialize the working dir
`terraform plan` | Preview what terra is about to do
`terraform apply` | Create the resources, actually do what was planned
`terraform fmt` | Correct any formatting errors in a *.tf file automagically
`terraform validate` | Validate config syntax
`* -auto-approve` | Skips confirmation prompt

# Installation 
[HashiCorp Docs](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) 
```
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install terraform
```