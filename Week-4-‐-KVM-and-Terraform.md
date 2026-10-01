# Deliverables
## Deliverable 1
Terraform apply creates VM successfully \
<img width="837" height="199" alt="{EF7726FF-6EB6-4D11-97C1-815DDCDFB65A}" src="https://github.com/user-attachments/assets/69ec6cf1-df7e-4376-b3de-41aa5f74f504" />

## Deliverable 2
VM is running \
<img width="669" height="109" alt="{A1D8B123-8C8E-4673-B61E-BA60198CF82D}" src="https://github.com/user-attachments/assets/087770a5-fa95-42c7-a024-30f875171a1d" />

## Deliverable 3
VNC display number is available \
<img width="884" height="51" alt="{E51C115D-CACA-4D03-A284-704C4DFFB9AB}" src="https://github.com/user-attachments/assets/27fc04bf-70ef-4691-9e3a-3777360fcd74" />

## Deliverable 4
VM graphical console is available \
<img width="942" height="856" alt="{295D9C01-F106-4CDD-B492-EE45B309F9FE}" src="https://github.com/user-attachments/assets/2a605268-5c6c-4461-b4fa-419d79e9f592" />

## Deliverable 5
`terraform destroy` deletes vm and removes image from disk \
<img width="850" height="40" alt="{69F93DA9-2B2F-4610-9D4B-9ADA102EFA02}" src="https://github.com/user-attachments/assets/ff9df707-eef1-4996-81dd-5d57d1c83f6d" /> \
> Prior to running `terraform destroy`

<img width="1123" height="132" alt="{FC113089-A8FC-493F-84E9-08D8278B983C}" src="https://github.com/user-attachments/assets/1fa22d2a-23eb-404a-a42a-a0fce1269aaa" /> \
> Terraform output

<img width="842" height="46" alt="{722605EE-973D-461D-9AB0-F2B977D3DDFD}" src="https://github.com/user-attachments/assets/33c9ca90-c06f-4e02-acaa-541c0a633c0c" /> \
> After running `terraform destroy`



# Reflection
I appreciated seeing how terraform can be used to quickly deploy multiple different types of VMs very quickly and repeatably. This method definitely feels a lot more robust and flexible than doing something like creating a custom bash script to achieve the same thing with virsh commands. That being said, I did find the syntax of writing in HCL/JSON somewhat difficult - especially since I was using a editor on my local machine and then copying the text over to the remote machine multiple times. I think in the future I need to find a better method fro file transfer and JSON editing. I think in the future I might also edit how my terraform files are written so that they are easier to copy into new VM configurations.