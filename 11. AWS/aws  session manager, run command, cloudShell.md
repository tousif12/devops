# AWS Quick Guide: Session Manager, Run Command, CloudShell

Three easy ways to work with AWS without SSH keys or local setup.

| Service | What it does | Use it when |
|---|---|---|
| SSM Session Manager | Opens a shell on an EC2 instance from the browser or CLI | You want to log in to a server |
| SSM Run Command | Runs a command on one or many instances at once | You want to run the same task on many servers |
| CloudShell | A ready-made terminal inside the AWS Console | You want to run AWS CLI commands quickly |

---

## 1. SSM Session Manager

### What is it?
Session Manager lets you connect to an EC2 instance **without SSH, without port 22, and without key pairs**. Access is controlled by IAM, and sessions can be logged.

### Setup (one time)

1. **Create an IAM Role for EC2**
   - IAM > Roles > Create role
   - Trusted entity: **AWS service > EC2**
   - Attach policy: **`AmazonSSMManagedInstanceCore`**
   - Name it, for example: `EC2-SSM-Role`

2. **Attach the role to your instance**
   - EC2 > select instance > Actions > Security > **Modify IAM role**
   - Choose `EC2-SSM-Role` > Update

3. **Check the SSM Agent**
   - Already installed on Amazon Linux 2/2023, Ubuntu (recent versions) and Windows Server AMIs.
   - The instance needs outbound internet (or VPC endpoints for SSM) to reach the SSM service.

4. **Wait 1 to 5 minutes**, then check:
   - Systems Manager > **Fleet Manager** (or Managed nodes). Your instance should show as **Online**.

### How to connect

**From the Console**
- EC2 > select instance > **Connect** > **Session Manager** tab > Connect

**From the CLI**
```bash
aws ssm start-session --target i-0123456789abcdef0
```
> Needs the Session Manager plugin installed on your laptop. (Not needed in CloudShell.)

### Example
```bash
# After connecting
sudo su - ec2-user
df -h            # check disk space
sudo systemctl status nginx
```

### Common problems
| Problem | Fix |
|---|---|
| Instance not showing in Fleet Manager | Check IAM role is attached with `AmazonSSMManagedInstanceCore` |
| Still not showing | Restart SSM agent: `sudo systemctl restart amazon-ssm-agent` |
| Private subnet with no internet | Add VPC endpoints: `ssm`, `ssmmessages`, `ec2messages` |

---

## 2. SSM Run Command

### What is it?
Run Command lets you **run scripts or commands on many instances at once**, without logging in to each one. Same IAM role setup as Session Manager.

### How to use (Console)
1. Systems Manager > **Run Command** > Run command
2. Document: **`AWS-RunShellScript`** (Linux) or **`AWS-RunPowerShellScript`** (Windows)
3. Commands: type your command, for example:
   ```bash
   sudo yum update -y
   ```
4. Targets: pick instances manually, or by **tag** (for example `Env = dev`)
5. Click **Run**, then check the output for each instance

### How to use (CLI)
```bash
# Run on one instance
aws ssm send-command \
  --instance-ids i-0123456789abcdef0 \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["uptime","df -h"]'

# Run on all instances with tag Env=dev
aws ssm send-command \
  --targets "Key=tag:Env,Values=dev" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["sudo systemctl restart nginx"]'
```

### See the output
```bash
aws ssm get-command-invocation \
  --command-id <COMMAND_ID> \
  --instance-id i-0123456789abcdef0
```

### Good use cases
- Patch or update many servers
- Restart a service across a fleet
- Collect logs or disk usage from all servers

---

## 3. AWS CloudShell

### What is it?
CloudShell is a **browser terminal inside the AWS Console**. It already has the AWS CLI and your current login credentials, so no setup is needed.

### How to open
- Click the **CloudShell icon** (`>_`) in the top bar of the AWS Console.

### What you get
- AWS CLI, Python, Node.js, git, and common tools preinstalled
- 1 GB of persistent storage in your home directory (per Region)
- Same permissions as the user you are logged in with
- No extra cost

### Examples
```bash
# Who am I?
aws sts get-caller-identity

# List S3 buckets
aws s3 ls

# List running EC2 instances
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" --output table

# Connect to an instance with Session Manager (plugin already included)
aws ssm start-session --target i-0123456789abcdef0
```

### Upload / download files
- Use **Actions > Upload file** or **Actions > Download file** in the CloudShell window.

---

## Quick Summary

- **Session Manager** = log in to one server safely, no SSH keys.
- **Run Command** = run the same command on many servers at once.
- **CloudShell** = instant AWS CLI terminal in the browser.
- Session Manager and Run Command both need the EC2 role with **`AmazonSSMManagedInstanceCore`**.
