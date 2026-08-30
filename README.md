># Lab 6: AWS Least Privilege Policy Review

## Lab Overview

This lab analyzes AWS IAM policies, users, roles, and groups for least privilege compliance against SOC 2 CC6.3 and NIST 800-53 AC-6 requirements. You'll build an automated compliance checker that validates privilege assignments, identifies excessive permissions, and generates comprehensive audit evidence for access control effectiveness.

## Why This Matters for GRC Engineers

Least privilege is a fundamental security principle required by most compliance frameworks. Auditors need evidence that:
- Users and roles have only the minimum permissions necessary
- Administrative access is properly justified and monitored
- Overly permissive policies are identified and remediated
- Privilege escalation risks are minimized

This lab automates the validation of privilege controls and generates audit-ready compliance evidence.

## Control Mapping

- **SOC 2 CC6.3** – Logical and physical access controls restrict unauthorized access to data and system resources
- **NIST 800-53 AC-6** – Least Privilege - Organization employs the principle of least privilege
- **NIST 800-53 AC-6(1)** – Authorize Access to Security Functions
- **NIST 800-53 AC-6(2)** – Non-Privileged Access for Nonsecurity Functions

## Learning Objectives

By completing this lab, you will:

1. **Analyze IAM Policies** - Review attached and inline policies for excessive permissions
2. **Assess Privilege Levels** - Identify administrative and high-risk access patterns
3. **Evaluate Policy Complexity** - Review wildcard usage and overly broad permissions
4. **Generate Risk Scores** - Calculate privilege risk based on policy analysis
5. **Create Compliance Evidence** - Produce detailed audit reports for access controls

## Prerequisites

### Environment Setup
- **Operating System**: macOS, Linux, or Windows with WSL
- **Python**: Version 3.9 or higher
- **AWS CLI**: Configured with appropriate credentials
- **IDE**: Windsurf IDE recommended ([Download here](https://codeium.com/windsurf))

### AWS Account Requirements
- Active AWS account with IAM users and roles
- IAM permissions for policy and user analysis
- Access to inline and managed policy documents

## Lab Setup Guide

### Step 1: Create Virtual Environment

**Using Windsurf IDE:**
1. Open Windsurf IDE
2. Open terminal in Windsurf (Terminal → New Terminal)
3. Navigate to your lab directory
4. Create and activate virtual environment:

```bash
# Create virtual environment
python3 -m venv privilege-lab-env

# Activate virtual environment
# On macOS/Linux:
source privilege-lab-env/bin/activate
# On Windows:
privilege-lab-env\Scripts\activate

# Verify activation (should show virtual environment path)
which python
```

### Step 2: Install Dependencies

```bash
# Install required packages
pip install boto3

# Verify installation
pip list | grep boto3
```

### Step 3: AWS Authentication Setup

**Option A: AWS CLI Profiles (Recommended)**
```bash
# Configure AWS CLI with profile
aws configure --profile your-profile-name
# Enter: Access Key ID, Secret Access Key, Region, Output format

# Test authentication
aws sts get-caller-identity --profile your-profile-name
```

**Option B: AWS Identity Center (SSO)**
```bash
# Configure SSO profile
aws configure sso --profile your-sso-profile

# Login to SSO
aws sso login --profile your-sso-profile

# Test authentication
aws sts get-caller-identity --profile your-sso-profile
```

## Required AWS Permissions

Your AWS credentials need the following IAM permissions:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "iam:ListUsers",
                "iam:ListRoles",
                "iam:ListAttachedUserPolicies",
                "iam:ListAttachedRolePolicies",
                "iam:ListUserPolicies",
                "iam:ListRolePolicies",
                "iam:GetUserPolicy",
                "iam:GetRolePolicy",
                "iam:ListGroupsForUser",
                "sts:GetCallerIdentity"
            ],
            "Resource": "*"
        }
    ]
}
```

## Running the Lab

### Basic Usage

```bash
# Activate virtual environment first
source privilege-lab-env/bin/activate

# Run with default AWS credentials
python privilege_analyzer.py

# Run with specific AWS profile
python privilege_analyzer.py --profile your-profile-name

# Run with specific region and output format
python privilege_analyzer.py --profile your-profile-name --region us-east-1 --output-format both
```

### Command Line Options

- `--profile PROFILE_NAME`: AWS CLI profile to use
- `--region REGION`: AWS region (default: us-east-1)
- `--output-format {json,csv,both}`: Output format (default: both)

### Sample Execution

```bash
python privilege_analyzer.py --profile grceng --output-format both
```

## Understanding the Results

### Compliance Checks Performed

#### Policy Analysis
1. **Administrative Policies**: Identifies users/roles with admin access
2. **High-Risk Actions**: Detects dangerous permissions (IAM, STS, wildcards)
3. **Wildcard Permissions**: Flags overly broad action and resource permissions
4. **Inline Policy Review**: Analyzes custom policies for excessive privileges
5. **Cross-Service Access**: Reviews multi-service permission patterns

#### Risk Scoring System
- **Administrative Policies**: +50 points per admin policy
- **High-Risk Actions**: +20 points per dangerous permission
- **Wildcard Actions**: +30 points for wildcard permissions
- **Wildcard Resources**: +15 points for broad resource access

### Risk Level Classification

- **CRITICAL**: Risk score ≥70 (Multiple admin policies or extensive wildcards)
- **HIGH**: Risk score ≥40 (Admin access or significant high-risk permissions)
- **MEDIUM**: Risk score ≥20 (Some concerning permissions)
- **LOW**: Risk score <20 (Appropriate privilege levels)

### Sample Output Files

**JSON Report** (`privilege_compliance_report_YYYYMMDD_HHMMSS.json`):
```json
{
    "account_id": "123456789012",
    "scan_timestamp": "2024-08-31T16:55:26.898000",
    "summary": {
        "total_entities": 38,
        "users": 5,
        "roles": 33,
        "critical_risk": 3,
        "high_risk": 9,
        "admin_policies_count": 8
    },
    "entities": [
        {
            "type": "USER",
            "name": "example-user",
            "risk_level": "HIGH",
            "risk_score": 50,
            "attached_policies": [
                {
                    "PolicyName": "AdministratorAccess",
                    "PolicyArn": "arn:aws:iam::aws:policy/AdministratorAccess"
                }
            ],
            "findings": [
                "Has administrative policy: AdministratorAccess"
            ],
            "recommendations": [
                "Review necessity of administrative access"
            ]
        }
    ],
    "executive_summary": "Privilege compliance assessment: 68.4% of entities follow least privilege principles. 3 entities have critical privilege violations requiring immediate review."
}
```

**CSV Summary** (`privilege_compliance_summary_YYYYMMDD_HHMMSS.csv`):
Contains tabular data showing entity type, risk level, policy counts, and recommendations.

## Testing Scenarios

### Test Case 1: Compliant Environment
- Users have specific, job-relevant permissions
- No unnecessary administrative access
- Minimal use of wildcard permissions
- Clear separation of duties

### Test Case 2: Mixed Compliance Environment
- Some users with appropriate permissions
- Several entities with administrative access
- Mix of specific and wildcard permissions
- Various risk levels across entities

### Test Case 3: Non-Compliant Environment
- Multiple users with administrative access
- Extensive use of wildcard permissions
- Overly broad resource access
- High privilege escalation risks

## Success Criteria

- [ ] Script successfully connects to AWS using specified profile
- [ ] All IAM users and roles are discovered and analyzed
- [ ] Policy documents are retrieved and parsed
- [ ] Risk scores are calculated based on privilege analysis
- [ ] Administrative and high-risk permissions are identified
- [ ] JSON and CSV reports are generated with complete findings
- [ ] Specific remediation recommendations are provided
- [ ] Executive summary accurately reflects privilege compliance posture

## Troubleshooting

### Common Issues and Solutions

**Issue: "AWS profile not found"**
```bash
# Solution: List available profiles
aws configure list-profiles

# Or configure new profile
aws configure --profile your-profile-name
```

**Issue: "Access denied" errors**
```bash
# Solution: Verify permissions
aws sts get-caller-identity --profile your-profile-name

# Test IAM permissions
aws iam list-users --profile your-profile-name --max-items 1
```

**Issue: "Cannot retrieve policy document" warnings**
- Some policies may have access restrictions
- The script handles these gracefully and reports what it can access
- Review IAM permissions if comprehensive analysis is needed

**Issue: "Large number of entities" performance**
- The script processes entities sequentially for accuracy
- Consider filtering specific users/roles if needed
- Monitor AWS API rate limits for large accounts

**Issue: Python import errors**
```bash
# Solution: Ensure virtual environment is activated
source privilege-lab-env/bin/activate

# Reinstall dependencies
pip install boto3
```

## Compliance Interpretation

### For Auditors

This lab generates evidence for:
- **SOC 2 Type II**: Demonstrates access control effectiveness and monitoring
- **NIST Cybersecurity Framework**: Shows identity and access management controls
- **ISO 27001**: Provides evidence of access control implementation
- **PCI DSS**: Validates least privilege requirements for cardholder data
- **HIPAA**: Demonstrates access controls for protected health information

### Key Compliance Questions Answered

1. **Do users have only necessary permissions?** - Comprehensive privilege analysis
2. **Is administrative access properly controlled?** - Admin policy identification and review
3. **Are overly broad permissions identified?** - Wildcard and high-risk permission detection
4. **Is privilege escalation risk minimized?** - Cross-service permission analysis
5. **Are access controls regularly reviewed?** - Automated compliance checking capability

## Advanced Features

### Extending the Script

Consider adding:
- **Permission usage analysis** - CloudTrail integration for unused permissions
- **Cross-account role analysis** - Trust relationship validation
- **Service-specific privilege checks** - Detailed analysis per AWS service
- **Policy simulation** - AWS Policy Simulator integration
- **Automated remediation** - Policy optimization recommendations
- **Compliance scoring** - Framework-specific compliance metrics
- **Historical analysis** - Permission changes over time

### Integration Opportunities

- **CI/CD Pipeline**: Automated privilege compliance checking
- **Infrastructure as Code**: Policy template validation
- **Security Information and Event Management (SIEM)**: Regular privilege reporting
- **Identity Governance**: Integration with identity management systems
- **Continuous Compliance**: Scheduled privilege assessments

## Next Steps

After completing this lab:

1. **Review Findings**: Analyze privilege violations with your security team
2. **Implement Remediation**: Remove unnecessary permissions and admin access
3. **Establish Policies**: Create organization-wide least privilege standards
4. **Automate Monitoring**: Consider integrating into continuous compliance monitoring
5. **Proceed to Lab 7**: Config Baseline Validation
6. **Document Evidence**: Save reports for audit documentation

## Real-World Application

### Audit Scenarios

This lab addresses common audit requirements:
- **"Demonstrate least privilege implementation"** - Comprehensive privilege analysis
- **"Show administrative access is controlled"** - Admin policy identification and justification
- **"Prove excessive permissions are identified"** - Risk scoring and violation detection
- **"Evidence of access control monitoring"** - Automated compliance checking capabilities

### Business Value

- **Risk Reduction**: Identify privilege violations before security incidents
- **Compliance Automation**: Reduce manual access control reviews
- **Audit Readiness**: Generate evidence for regulatory assessments
- **Security Posture**: Improve overall access control effectiveness
- **Cost Management**: Optimize IAM policy complexity and maintenance

## Cleanup

When finished with the lab:

```bash
# Deactivate virtual environment
deactivate

# Optional: Remove virtual environment
rm -rf privilege-lab-env

# Keep generated reports for documentation
ls -la *.json *.csv
```

## Support and Resources

- **AWS IAM Best Practices**: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- **AWS Policy Simulator**: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html
- **Least Privilege Guidelines**: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege
- **Windsurf IDE**: https://codeium.com/windsurf
- **Boto3 Documentation**: https://boto3.amazonaws.com/v1/documentation/api/latest/

---

**Lab Created By**: GRC Engineering Team  
**Version**: 1.0  
**Last Updated**: August 31, 2024
