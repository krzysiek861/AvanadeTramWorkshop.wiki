## Deployment

Open PowerShell window from the following directory:

`\AvanadeWorkshop\src\Avanade.AzureWorkshop.ResourceGroup`.

Type:

`az login`

Provide your credentials and continue.

Check if you have more than one subscription:

`az account list --output table`

![List of subscriptions](https://i.ibb.co/wNgSLmc/az-list.png)

If so, then select one you wish to use:

`az account set --subscription <subscription_id>`

Run template deployment:

`az deployment sub create --name demeRG --location westeurope --template-file main.bicep --parameters prefix='mypref'`

The script should run and new resource groups should be created. One contains script files, the other one resources.

Once deployment is finished, review all the resources in the [Azure Portal](https://portal.azure.com).


## Obstacles

In case of Powershell execution policy error, allow untrusted script to be run:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`