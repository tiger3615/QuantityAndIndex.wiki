# What is QuantityAndIndex(QnI)?
QnI can calculate how many server instance running in a group, which named "Quantity"; and figure out the sequence number named "Index" which start from 0 by compare IP.

# Why we need Quantity and Index?
These numbers are very useful for assign data which process by many app instances by formula targetNumber%Quantity == Index.
* Scenario 1:  Many App instance fetch data from DB, how to assign to different App server node.
SQL is ... where id%AppInstanceQuantity == currentServerIndex
* Scenario 2: There are 4 slave DB, Which one should current App instance node to read?
Code is DBIndex = currentServerIndex % DBInstanceQuantity.

# How to use QnI?
1. Put QnI.jar in classpath.
2. Configure file.
`{
	"IPs":["100.120.5.13","100.120.5.31"],
	"port":2001,
	"scanServerIntervalMs":2000,
	"registerIntervalMs":1000
}`
3. Code:`QnI.init();
		QnI.getServerQuantity();QnI.getSelfIndex();`