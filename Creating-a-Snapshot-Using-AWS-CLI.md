# AWS CLI

This document describes how to generate a Snapshot (backup) of an AWS S3 instance using the AWS CLI.  This process is necessary to run after each deployment.

## Snapshots vs AMI
According to AWS, AMIs (Amazon Machine Images) are not utilized for S3, only EC2 instances. An AMI is a essentially a template that contains a software configuration (such as an operating system, an application server, applications). From an AMI, you launch an instance, which is a copy of the AMI running as a virtual server in the cloud. Snapshots are used to  back up data on your EBS (Elastic Block Store) volumes to Amazon S3 by taking point in time snapshots. Snapshots are incremental backups, which means that only the blocks on the device that have changed after your most recent snapshot are saved. When you delete a snapshot, only the data exclusive to that snapshot is removed.

## Prerequisites

- Setup AWS CLI [as described in the AWS documentation](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html) or click below for a seven minute video.

<a href="https://youtu.be/FwbavIglhis" target="_blank"><img src="https://i.ytimg.com/vi/dfh--_gXQls/hqdefault.jpg?custom=true&w=168&h=94&stc=true&jpg444=true&jpgq=90&sp=68&sigh=-XiGPVzCFH5G5Ynj341FkrNO9go" width="240" height="180" border="10" /></a>
- [Install jq](https://stedolan.github.io/jq/)
- Install [colordiff](https://github.com/daveewart/colordiff)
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

## Listing all VPCs in an environment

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
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.0.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1c
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1a
subnet-ffffffff	vpc-ffffffff	available	10.xxxx.00.0/24	us-east-1b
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

