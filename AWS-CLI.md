# AWS CLI

## Prerequisites for Setup

- Setup AWS CLI [as described in the AWS documentation](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html) or click below for an on point seven minute video.

<a href="https://youtu.be/FwbavIglhis" target="_blank"><img src="https://i.ytimg.com/vi/dfh--_gXQls/hqdefault.jpg?custom=true&w=168&h=94&stc=true&jpg444=true&jpgq=90&sp=68&sigh=-XiGPVzCFH5G5Ynj341FkrNO9go" width="240" height="180" border="10" /></a>
- Install jq
- Install colordiff
- Set the `STATE_REPO_DIR` environment variable to the location of the state-repo.

## Quick start
Perform the following to take a snapshot and diff the entire environment.

Clone awsctl project

```
git clone https://github.xxx.xxxx.net/xxxx/awsctl.git
```

Add awsctl to your PATH

```
export PATH=$PATH:$PWD/awsctl
```

Check out the cloud-state repository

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

# Commands
## State Commands
Those are the top level commands and should be used by automation scripts.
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
If you plan to use awsctl directly run `awsctl setup` first to cache the entire state of the aws environment to the `$AWSCTL_HOME/awsctl` directory.

### Use Cases for awsctl

- List all VPCs in an environment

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
vpc-ffffffff9	available	10.xx.0.0/16
vpc-ffffffff	available	10.0.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.x.0.0/16
vpc-ffffffff	available	10.xxx.0.0/16
vpc-ffffffff	available	10.x.x.0/24
vpc-ffffffff	available	10.xx.xxx.0/24
vpc-ffffffff	available	10.xxx.0.0/24
vpc-ffffffff3	available	10.xxx.0.0/16
```

- describe a VPC by VPC-ID

```
$ awsctl describe vpcs --vpcId vpc-6b93160f
{
  "VpcId": "vpc-6b93160f",
  "InstanceTenancy": "default",
  "Tags": [
    {
      "Value": "dev-drm-vpc-20151113-VpcsDrmVpc-1XVQOPLAYPM92",
      "Key": "Name"
    },
    {
      "Value": "DrmVpcId",
      "Key": "aws:cloudformation:logical-id"
    },
    {
      "Value": "arn:aws:cloudformation:us-east-1:465404450664:stack/dev-drm-vpc-20151113-VpcsDrmVpc-1XVQOPLAYPM92/70260980-8a3c-11e5-ba74-50d5018a1236",
      "Key": "aws:cloudformation:stack-id"
    },
    {
      "Value": "dev-drm-vpc-20151113-VpcsDrmVpc-1XVQOPLAYPM92",
      "Key": "aws:cloudformation:stack-name"
    }
  ],
  "State": "available",
  "DhcpOptionsId": "dopt-143af371",
  "CidrBlock": "10.117.0.0/16",
  "IsDefault": false
}
```
- List subnets by VPC-ID

```
$ awsctl list subnets --vpcId vpc-6b93160f
SUBNET ID		VPC ID			STATE		CIDR BLOCK		AVAILABILITY-ZONE
subnet-90595ebb	vpc-6b93160f	available	10.117.40.0/24	us-east-1a
subnet-46595e6d	vpc-6b93160f	available	10.117.0.0/24	us-east-1a
subnet-df5a4e86	vpc-6b93160f	available	10.117.42.0/24	us-east-1c
subnet-95595ebe	vpc-6b93160f	available	10.117.30.0/24	us-east-1a
subnet-fdc7358b	vpc-6b93160f	available	10.117.51.0/24	us-east-1b
subnet-da5a4e83	vpc-6b93160f	available	10.117.22.0/24	us-east-1c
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
subnet-ea595ec1	vpc-6b93160f	available	10.117.10.0/24	us-east-1a
subnet-e6c73590	vpc-6b93160f	available	10.117.71.0/24	us-east-1b
subnet-dc5a4e85	vpc-6b93160f	available	10.117.62.0/24	us-east-1c
subnet-db5a4e82	vpc-6b93160f	available	10.117.52.0/24	us-east-1c
subnet-eb595ec0	vpc-6b93160f	available	10.117.70.0/24	us-east-1a
subnet-38c7354e	vpc-6b93160f	available	10.117.1.0/24	us-east-1b
```

- describe subnets by subnet ID

```
awsctl describe subnets --subnetId subnet-94595ebf
[
  {
    "VpcId": "vpc-6b93160f",
    "Tags": [
      {
        "Value": "arn:aws:cloudformation:us-east-1:465404450664:stack/dev-drm-vpc-20151113-VpcsDrmNetworking-M8OQNELBE87A/d8823170-8a3c-11e5-b408-500150b34cb4",
        "Key": "aws:cloudformation:stack-id"
      },
      {
        "Value": "ZtrusteeAVpcSubnet",
        "Key": "aws:cloudformation:logical-id"
      },
      {
        "Value": "dev-drm-vpc-20151113-VpcsDrmNetworking-M8OQNELBE87A",
        "Key": "aws:cloudformation:stack-name"
      },
      {
        "Value": "dev-drm-vpc-20151113-VpcsDrmNetworking-M8OQNELBE87A ztrustee_a",
        "Key": "Name"
      }
    ],
    "CidrBlock": "10.117.50.0/24",
    "MapPublicIpOnLaunch": false,
    "DefaultForAz": false,
    "State": "available",
    "AvailabilityZone": "us-east-1a",
    "SubnetId": "subnet-94595ebf",
    "AvailableIpAddressCount": 250
  }
]
```

- List route tables by VPC-ID

```
$ awsctl list routetables --vpcId vpc-6b93160f
VPC ID		ROUTE-TABLE ID
vpc-6b93160f	rtb-6b1c6b0f
vpc-6b93160f	rtb-7b1c6b1f
vpc-6b93160f	rtb-441c6b20
vpc-6b93160f	rtb-451c6b21
```

- Describe route table by route table ID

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
        "DestinationCidrBlock": "10.117.0.0/16",
        "State": "active",
        "Origin": "CreateRouteTable"
      }
    ]
  }
]
```

## Other Commands
- Describe subnets by VPC-ID. Outputs the Description of all the subnets associated with a VPC-ID.
- Describe route tables by VPC-ID. Outputs the description of all route tables associated with a VPC-ID.