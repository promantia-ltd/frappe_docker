

# Changes in promantia version

## List of changes

* All changes are in the p-development folder within frappe-docker repo in this repository  
* The list of changes are  
  * devcontainer.yaml \- changed to  p-devcontainer.yam  and configuration added for time-zone ( original file is from devcontainer-example/devcontainer.yaml )  
    

```json
"containerEnv": {
    "TZ": "Asia/Kolkata"
}
```

  * docker-compose.yaml \- commended the maria-db docker service so that it calls maria-db running on the base machine  
  * promantia-installer.py \- a version of [installer.py](http://installer.py) that takes additional parameters (db\_host, db\_port, db\_name, db\_root\_user, db\_root\_password )   
  * promantia-dev-apps.json \- has a list of apps for installing a promantia instance  
  * V16demo.json \- a v16 demo instance ( with all standard apps ) apps file   
  * V16demo.json \- a v16 demo instance creation script

## Steps to create an instance

1. After copying devcontainer-example to .devcontainer , override the devcontainer.yaml from the p-development folder  
2. Review the sh file for the instance you are building and then invoke the sh file from the development folder