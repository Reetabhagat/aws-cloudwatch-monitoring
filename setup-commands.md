# CloudWatch Agent Setup Steps

1. Launch EC2 instance
2. Attach IAM Role with policy:
   CloudWatchAgentServerPolicy

3. Install CloudWatch Agent

sudo yum install amazon-cloudwatch-agent

4. Run configuration wizard

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

5. Start agent

sudo systemctl start amazon-cloudwatch-agent

6. Check status

sudo systemctl status amazon-cloudwatch-agent