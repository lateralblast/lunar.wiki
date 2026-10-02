[[aws.jpg]]

AWS
===

CIS benchmarks:

https://benchmarks.cisecurity.org/downloads/multiform/index.cfm

AWS CIS Page:

https://aws.amazon.com/blogs/security/tag/cis-aws-foundations-benchmark/

AWS Security:

https://aws.amazon.com/blogs/security/

Example usage
-------------

List AWS reports:

```
$ ./lunar.sh -W

AWS Security Tests:

./modules/aws/database/audit_aws_ec
./modules/aws/database/audit_aws_rec_ec
./modules/aws/database/audit_aws_rds
./modules/aws/database/audit_aws_rec_rds
./modules/aws/database/audit_aws_rec_redshift
./modules/aws/database/audit_aws_redshift
./modules/aws/database/audit_aws_rec_dynamodb
./modules/aws/config/audit_aws_cf
./modules/aws/config/audit_aws_support_role
./modules/aws/config/audit_aws_config
./modules/aws/security/audit_aws_password_policy
./modules/aws/security/audit_aws_mfa
./modules/aws/security/audit_aws_iam
./modules/aws/security/audit_aws_sgs
./modules/aws/security/audit_aws_access_keys
./modules/aws/security/audit_aws_keys
./modules/aws/security/audit_aws_certs
./modules/aws/security/audit_aws_creds
./modules/aws/network/audit_aws_vpcs
./modules/aws/network/audit_aws_dns
./modules/aws/network/audit_aws_rec_vpcs
./modules/aws/storage/audit_aws_cdn
./modules/aws/storage/audit_aws_s3
./modules/aws/compute/audit_aws_ses
./modules/aws/compute/audit_aws_es
./modules/aws/compute/audit_aws_rec_es
./modules/aws/compute/audit_aws_rec_elb
./modules/aws/compute/audit_aws_rec_ec2
./modules/aws/compute/audit_aws_ec2
./modules/aws/compute/audit_aws_elb
./modules/aws/logging/audit_aws_monitoring
./modules/aws/logging/audit_aws_rec_monitoring
./modules/aws/logging/audit_aws_logging
./modules/aws/logging/audit_aws_sns
./modules/aws/logging/audit_aws_rec_inspector
./modules/aws/logging/audit_aws_inspector
```

Perform a specific AWS report:

```
$ ./lunar.sh -s audit_aws_access_keys

Running:   In audit mode (no changes will be made to system)
           Filesystem checks will not be done

Auditing:  Selecting audit_aws_access_keys

# SYSTEM INFORMATION:

Platform:  i386
Vendor:    Apple
Name:      Darwin
Version:   10.12
Update:    3

Checking:  If node is managed
Notice:    Node is not managed

Secure:    Account spindler has key access enabled and has used their AWS API credentials [1 Passes]
Secure:    Account spindler has key access enabled and has used their AWS API credentials [2 Passes]

Tests:     2
Secure:    2
Warnings:  0
```

Perform all AWS reports:

```
$ ./lunar.sh -w
```