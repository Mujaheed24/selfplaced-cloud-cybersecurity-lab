# Infrastructure Teardown Checklist

1. Terminate EC2 Instances: `aws ec2 terminate-instances --instance-ids $INSTANCE_ID`
2. Delete Security Groups: `aws ec2 delete-security-group --group-id $SG_ID`
3. Delete Subnet: `aws ec2 delete-subnet --subnet-id $SUBNET_ID`
4. Delete Route Table: `aws ec2 delete-route-table --route-table-id $RT_ID`
5. Detach IGW: `aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID`
6. Delete IGW: `aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID`
7. Delete VPC: `aws ec2 delete-vpc --vpc-id $VPC_ID`
