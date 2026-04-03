vpc>cidr>subnet>igw>route table(must be associated to a vpc like igw)(one must set the ROUTES(destination(0.0.0.0/0(ip)and target(igw/nat/local))))>SUBNETASSOCIATION(adding the existing desired subnets to the route table)
cidr 
method for allocating ip addresses
used in sg rules and aws networking in general
helps to define an ip range
10.0.0.0/32 - one ip
0.0.0.0/0 - all ips
it consists of two components(baseip/subnet mask which translates like this in reality - 10.0.0.0/24/32/0)
vpc cidr shouldn't overlap with your other networks
a single vpc can have multiple cidrs(10.0.0.0/16 and 10.1.0.0/16 and max of 5 ipv4 cidrs within the vpc)
========================================================================================
subnet
aws reserves 5 ip addresses(first 4 and last 1) in each subnet
these 5 ip addresses ain't available for use and can't be aasigned to any instance
example if cidr block 10.0.0.0/24, then reserved ip addresses are
10.0.0.0 - Network address
10.0.0.1 - reserved by aws for vpc router
10.0.0.2 - for mapping to amazon-provided DNS
10.0.0.3 - for future use
10.0.0.255 - network broadcast address
what makes the subnet public and privater
========================================================================================
igw
allows resources(eg:ec2/lambda) in a vpc connect to the internet
must be created separately from a vpc
one vps can only be attached to one igw
igw on their own don't allow internet access
Route tables must be edited

Bastion Hosts
we can use a bastion host to ssh into our private ec2 instances
bastion is in the public subnet which is then connected to all other private subnets
bastion host sg must allow inbound from internet on port 22 from restricted cidr, the public cidr of your corporation
========================================================================================
NAT
AWS managed NAT, higher bandwidth, HA and no administration
created in a specific AZ and uses the eip
can't be used by ec2 instance in the same subnet(only from another subnet)
Requires an igw(private subnet>NAT gateway>igw) which translates to nat gateway without work with the igw
should be deployed in public subnet and public subnet should have route to igw to the destination