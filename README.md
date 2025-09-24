# Infrastructure in Yandex Cloud

### Please, check .gitignore to see, which files are needed

# GET IAM token before

```bash
export TF_VAR_token=$(yc iam create-token)
```

# GET IAM key for s3 backet

```bash
yc iam key create \
 --service-account-id <id> \
 --folder-name <name> \  
 --output key.json
```

after that:

```bash
export ACCESS_KEY="<идентификатор*ключа>"
export SECRET_KEY="<секретный*ключ>"
```

# terraform

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

# ansible

```bash
ansible all -m ping
ansible-playbook playbook.yml
```
