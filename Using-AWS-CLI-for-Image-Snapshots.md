# AWS CLI

<table style="width:100%">
  <tr>
    <th>Firstname</th>
    <th>Lastname</th> 
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td> 
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td> 
    <td>94</td>
  </tr>
</table>

## Prerequisites for Setup

- Setup AWS CLI [as described in the AWS documentation](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html) or click below for an on point seven minute video.

<a href="https://youtu.be/FwbavIglhis" target="_blank"><img src="https://i.ytimg.com/vi/dfh--_gXQls/hqdefault.jpg?custom=true&w=168&h=94&stc=true&jpg444=true&jpgq=90&sp=68&sigh=-XiGPVzCFH5G5Ynj341FkrNO9go" width="240" height="180" border="10" /></a>
- [Install jq](https://stedolan.github.io/jq/)
- Install colordiff
- Set the `STATE_REPO_DIR` environment variable to the location of the state-repo.

# Commands
## State Commands
The top level commands and should be used by automation scripts.
- `init-state` takes a snapshot of the current state and places is within `STATE_REPO_DIR`.
- `diff-state` takes a new snapshot of the current state and places it within `/tmp` then compares the state to the saved state under `STATE_REPO_DIR`.
- `commit-state` commits the diffs to git under `STATE_REPO_DIR`.


## aws-state Commands
```
aws-state setup
aws-state capture vpc-ffffffff --create # --create is passed the first time only
aws-state diff vpc-ffffffff
```

## awsctl Commands
If you plan to use awsctl directly run `awsctl setup` beforehand to cache the entire state of the AWS environment to the `$AWSCTL_HOME/awsctl` directory.

## Instructions
Perform the following to take a snapshot and diff the entire environment.

Clone the awsctl project

```
git clone https://github.xxx.xxxx.net/xxxx/awsctl.git
```

Add awsctl to your PATH

```
export PATH=$PATH:$PWD/awsctl
```

Clone the cloud-state repository

```
git clone https://github.xxx.xxxx.net/xxx/cloud-state.git
```

set the `STATE_REPO_DIR` environment variable

```
export STATE_REPO_DIR=$PWD/cloud-state
```

Run the script

```
diff-commit-all
```


# Use Cases for awsctl

## List all VPCs in an environment

```
$ awsctl list vpcs
VPC ID			STATE		CIDR BLOCK
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.xx.xxx.0/24
vpc-ffffffff	available	10.xx.0.0/16
vpc-ffffffff	available	10.0.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.x.x.0/24
vpc-ffffffff	available	10.xx.xxx.0/24
vpc-ffffffff	available	10.xxx.0.0/24
vpc-ffffffff	available	10.xxx.0.0/16
```

## Describe VPC by VPC-ID

```
$ awsctl describe vpcs --vpcId vpc-xxxxxxxx
{
  "VpcId": "vpc-xxxxxxxx",
  "InstanceTenancy": "default",
  "Tags": [
    {
      "Value": "dev-drm-vpc-xxxxxxxx-xxxxxxxxxxxx-xxxxxxxxxxxxx",
      "Key": "Name"
    },
    {
      "Value": "DrmVpcId",
      "Key": "aws:cloudformation:logical-id"
    },
    {
      "Value": "arn:aws:cloudformation:us-east-1:xxxxxxxxxxxx:stack/dev-drm-vpc-xxxxxxxx-VpcsDrmVpc-xxxxxxxxxx/xxxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxx",
      "Key": "aws:cloudformation:stack-id"
    },
    {
      "Value": "dev-drm-vpc-xxxxxxxx-VpcsDrmVpc-xxxxxxxxxx",
      "Key": "aws:cloudformation:stack-name"
    }
  ],
  "State": "available",
  "DhcpOptionsId": "dopt-xxxxxxxx",
  "CidrBlock": "10.xxxx.0.0/16",
  "IsDefault": false
}
```
## Listing subnets by VPC-ID

```
$ awsctl list subnets --vpcId vpc-6b93160f
SUBNET ID		VPC ID			STATE		CIDR BLOCK		AVAILABILITY-ZONE
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-6b93160f	available	10.xxxx.0.0/24	us-east-1a
subnet-ffffffff	vpc-6b93160f	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-6b93160f	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-6b93160f	available	10.117.51.0/24	us-east-1b
subnet-ffffffff	vpc-6b93160f	available	10.117.22.0/24	us-east-1c
subnet-fcc7358a	vpc-6b93160f	available	10.117.31.0/24	us-east-1b
subnet-94595ebf	vpc-6b93160f	available	10.117.50.0/24	us-east-1a
subnet-dd5a4e84	vpc-6b93160f	available	10.117.72.0/24	us-east-1c
subnet-755a4e2c	vpc-6b93160f	available	10.117.2.0/24	us-east-1c
subnet-fbc7358d	vpc-6b93160f	available	10.117.61.0/24	us-east-1b
subnet-de5a4e87	vpc-6b93160f	available	10.117.12.0/24	us-east-1c
subnet-96595ebd	vpc-6b93160f	available	10.117.60.0/24	us-east-1a
subnet-fac7358c	vpc-6b93160f	available	10.117.41.0/24	us-east-1b
subnet-f8c7358e	vpc-6b93160f	available	10.117.21.0/24	us-east-1b
subnet-d15a4e88	vpc-6b93160f	available	10.117.32.0/24	us-east-1c
subnet-f9c7358f	vpc-6b93160f	available	10.117.11.0/24	us-east-1b
subnet-97595ebc	vpc-6b93160f	available	10.117.20.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.117.10.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.117.71.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.117.62.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.117.52.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.117.70.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.117.1.0/24	us-east-1b
```

## Describe subnets by subnet ID

```
awsctl describe subnets --subnetId subnet-xxxxxx
[
  {
    "VpcId": "vpc-xxxxxxxx",
    "Tags": [
      {
        "Value": "arn:aws:cloudformation:us-east-1:465404450664:stack/dev-drm-vpc-xxxxxxxx-VpcsDrmNetworking-xxxxxxx/xxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxx",
        "Key": "aws:cloudformation:stack-id"
      },
      {
        "Value": "ZtrusteeAVpcSubnet",
        "Key": "aws:cloudformation:logical-id"
      },
      {
        "Value": "dev-drm-vpc-xxxxxxxx-VpcsDrmNetworking-xxxxxxxx",
        "Key": "aws:cloudformation:stack-name"
      },
      {
        "Value": "dev-drm-vpc-xxxxxxxx-VpcsDrmNetworking-xxxxxxxx ztrustee_a",
        "Key": "Name"
      }
    ],
    "CidrBlock": "10.xxxx.xx.0/24",
    "MapPublicIpOnLaunch": false,
    "DefaultForAz": false,
    "State": "available",
    "AvailabilityZone": "us-east-1a",
    "SubnetId": "subnet-xxxxxxxx",
    "AvailableIpAddressCount": 250
  }
]
```

## Listing route tables by VPC-ID

```
$ awsctl list routetables --vpcId vpc-xxxxxxxx
VPC ID		ROUTE-TABLE ID
vpc-xxxxxxxx	rtb-xxxxxxxx
vpc-xxxxxxxx	rtb-xxxxxxxx
vpc-xxxxxxxx	rtb-xxxxxxxx
vpc-xxxxxxxx	rtb-xxxxxxxx
```

## Describing route table by route table ID

```
$ awsctl describe routetables --routeTableId rtb-6b1c6b0f
[
  {
    "Associations": [
      {
        "RouteTableAssociationId": "rtbassoc-ffd6de9b",
        "Main": true,
        "RouteTableId": "rtb-6b1c6b0f"
      }
    ],
    "RouteTableId": "rtb-6b1c6b0f",
    "VpcId": "vpc-6b93160f",
    "PropagatingVgws": [],
    "Tags": [],
    "Routes": [
      {
        "GatewayId": "local",
        "DestinationCidrBlock": "10.xxx.0.0/16",
        "State": "active",
        "Origin": "CreateRouteTable"
      }
    ]
  }
]
```

