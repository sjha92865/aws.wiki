Welcome to the aws wiki!

For EC2 instances without a public IP a NAT gateway (or NAT instance) is required in order to access anything outside of the VPC.
https://www.cyberciti.biz/faq/copy-command/


CREATE USER 'myuser'@'%' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%';
flush privileges;

* https://techviewleo.com/how-to-install-mysql-8-on-amazon-linux-2/
* https://www.youtube.com/watch?v=3L2moOZy3Yw
* https://www.youtube.com/watch?v=yCl8wkdSHA8
* https://www.cloudzero.com/blog/reduce-nat-gateway-costs

###  Docs to add private Network Access Control List (NACL).-->4 private subnet similar to security group.
https://dev.to/aws-builders/secure-aws-vpc-using-public-and-private-subnets-4nih


* EC2 instances are reachable over the internet even if you have protections such as NACLs or security groups if a public IP address is associated with an instance. To minimize the risk of unauthorized access to your instances, do not allow public IP associations unless absolutely necessary.

* As best practice, all EC2 instances that are not Internet-facing should run within a private subnet, behind a NAT gateway that allows downloading software updates and implementing security patches or accessing other AWS resources like SQS and SNS