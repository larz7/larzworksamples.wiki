# AWS Infrastructure

AWS is a large, cavernous infrastructure through which we occupy a small part.  This small part of the greater whole is still very large and unwieldy for us to manage as our technical needs continue to scale.



This document describes how to generate a Snapshot (backup) of an AWS instance using the AWS CLI.  This process is necessary to run after each deployment.

## Snapshots vs AMI
AMIs (Amazon Machine Images) are not utilized for S3, only EC2. An AMI is an instance that runs as a virtual server within AWS. Snapshots are used to back up data on EBS (Elastic Block Store) volumes on AWS S3 by taking point in time, incremental backups. This means only the blocks on the device that have changed after the most recent snapshot are saved. An AMI captures the entire instance, including metadata.

## Prerequisites

- Setup AWS CLI [as described in the AWS documentation](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html) or click below for a seven minute video.

<a href="https://youtu.be/FwbavIglhis" target="_blank"><img src="https://i.ytimg.com/vi/dfh--_gXQls/hqdefault.jpg?custom=true&w=168&h=94&stc=true&jpg444=true&jpgq=90&sp=68&sigh=-XiGPVzCFH5G5Ynj341FkrNO9go" width="240" height="180" border="10" /></a>
- [Install jq](https://stedolan.github.io/jq/)
- Install [colordiff](https://github.com/daveewart/colordiff)
- Set the `STATE_REPO_DIR` environment variable to the location of the state-repo.

#Configuring AWS CLI
After installing AWS CLI, configure it using the AWS configure command

aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: ENTER

Creating Shell Script
Use the script below to copy code to snapshot.sh and set it as cron for automatic timely backup. You can find an explanation of script in comments.

#!/bin/bash

# Volume list file will have volume-id:Volume-name format

VOLUMES_LIST = /var/log/volumes-list
SNAPSHOT_INFO = /var/log/snapshot_info
DATE = `date +%Y-%m-%d`
REGION = "eu-west-1"

# Snapshots Retention Period for each volume snapshot
RETENTION=6

SNAP_CREATION = /var/log/snap_creation
SNAP_DELETION = /var/log/snap_deletion

EMAIL_LIST = abc@domain.com

echo "List of Snapshots Creation Status" > $SNAP_CREATION
echo "List of Snapshots Deletion Status" > $SNAP_DELETION

# Check whether the volumes list file is available or not?

if [ -f $VOLUMES_LIST ]; then

# Creating Snapshot for each volume using for loop

for VOL_INFO in `cat $VOLUMES_LIST`
do
# Getting the Volume ID and Volume Name into the Separate Variables.

VOL_ID = `echo $VOL_INFO | awk -F":" '{print $1}'`
VOL_NAME = `echo $VOL_INFO | awk -F":" '{print $2}'`

# Creating the Snapshot of the Volumes with Proper Description.

DESCRIPTION = "${VOL_NAME}_${DATE}"

/usr/local/bin/aws ec2 create-snapshot --volume-id $VOL_ID --description "$DESCRIPTION" --region $REGION &>> $SNAP_CREATION
done
else
echo "Volumes list file is not available : $VOLUMES_LIST Exiting." | mail -s "Snapshots Creation Status" $EMAIL_LIST
exit 1
fi

echo >> $SNAP_CREATION
echo >> $SNAP_CREATION

# Deleting the Snapshots which are 10 days old.

for VOL_INFO in `cat $VOLUMES_LIST`
do

# Getting the Volume ID and Volume Name into the Separate Variables.

VOL_ID = `echo $VOL_INFO | awk -F":" '{print $1}'`
VOL_NAME = `echo $VOL_INFO | awk -F":" '{print $2}'`

# Getting the Snapshot details of each volume.

/usr/local/bin/aws ec2 describe-snapshots --query Snapshots[*].[SnapshotId,VolumeId,Description,StartTime] --output text --filters "Name=status,Values=completed" "Name=volume-id,Values=$VOL_ID" | grep -v "CreateImage" > $SNAPSHOT_INFO

# Snapshots Retention Period Checking and if it crosses delete them.

while read SNAP_INFO
do
SNAP_ID=`echo $SNAP_INFO | awk '{print $1}'`
echo $SNAP_ID
SNAP_DATE=`echo $SNAP_INFO | awk '{print $4}' | awk -F"T" '{print $1}'`
echo $SNAP_DATE

# Getting the no.of days difference between a snapshot and present day.

RETENTION_DIFF = `echo $(($(($(date -d "$DATE" "+%s") - $(date -d "$SNAP_DATE" "+%s"))) / 86400))`
echo $RETENTION_DIFF

# Deleting the Snapshots which are older than the Retention Period

if [ $RETENTION -lt $RETENTION_DIFF ];
then
/usr/local/bin/aws ec2 delete-snapshot --snapshot-id $SNAP_ID --region $REGION --output text> /tmp/snap_del
echo DELETING $SNAP_INFO >> $SNAP_DELETION
fi
done < $SNAPSHOT_INFO
done

echo >> $SNAP_DELETION

# Merging the Snap Creation and Deletion Data

cat $SNAP_CREATION $SNAP_DELETION > /var/log/mail_report

# Sending the mail Update

cat /var/log/mail_report | mail -s "Volume Snapshots Status" $EMAIL_LIST

Follow the steps below for creating and running shell script:

Create a script by the name of snapshot.sh using command below.
Set it as a cron in crontab.
# Edit Cron File
crontab -e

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
        "Value": "arn:aws:cloudformation:us-east-1:xxxxffxxxxxx:stack/dev-drm-vpc-xxxxxxxx-VpcsDrmNetworking-xxxxxxx/xxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxx",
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
        "RouteTableAssociationId": "rtbassoc-fffffff",
        "Main": true,
        "RouteTableId": "rtb-fffffff"
      }
    ],
    "RouteTableId": "rtb-fffffff",
    "VpcId": "vpc-fffffff",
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

