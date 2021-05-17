# AWS Systems Manager
Page of tips and how-tos for AWS SSM.

***

## <a name="FleetManager"></a> Check Managed Instances in fleet

In AWS Systems Manager console, navigate menu 'Node Management / Fleet Manager'. All Managed EC2 Instances in the fleet are displayed. If instances are missing here, they possibly do not have correct IAM Role (AmazonEC2RoleforSSM) assigned and/or do not have SSM-agent installed.

## <a name="RunCommand"></a> Run a command

