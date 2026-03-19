# oddball-code-challenge-repo-1773929851142-mcmillan-junior-devops-engineer

# DevOps Coding Challenge

## Problem Description
Logan, this coding challenge is designed for a **Junior Devops Engineer** position and is intentionally scoped for a **junior level** candidate to complete in about **90 minutes**.

You will work on a small infrastructure-as-code and automation task that reflects common entry-level DevOps responsibilities: defining simple cloud infrastructure, parameterizing configuration, and validating outputs. The challenge emphasizes practical skills relevant to a Junior Devops Engineer role, including working with Terraform, organizing configuration cleanly, and producing predictable infrastructure outputs.

This exercise is tailored toward a Junior Devops Engineer role with a stronger emphasis on job expectations such as infrastructure automation, cloud configuration, and maintainability, while still reflecting hands-on scripting and technical fundamentals that may align with your background.

Your goal is to complete and improve the provided Terraform project so that it can provision a basic AWS networking and compute-ready foundation in a clean, reusable way.

## Requirements
Complete the starter project by implementing the following:

1. Update the Terraform configuration so it provisions:
   - One VPC
   - Two public subnets in different availability zones
   - One internet gateway
   - One route table with a default route to the internet gateway
   - Route table associations for both public subnets
   - One security group that allows:
     - inbound SSH from a configurable CIDR block
     - inbound HTTP from `0.0.0.0/0`
     - all outbound traffic

2. Add variables where appropriate so the configuration is reusable.

3. Ensure tags are applied consistently to all supported resources using the provided naming pattern.

4. Add outputs for:
   - VPC ID
   - Public subnet IDs
   - Security group ID

5. Keep the code readable and beginner-friendly.

### Constraints
- Do not add unnecessary complexity.
- Do not use Terraform modules from the public registry.
- Keep the solution focused and completable in 90 minutes.
- The starter files should remain functional after your changes.

## Technical Specifications
- Use **Terraform >= 1.5**
- Use **AWS provider ~> 5.0**
- Region should remain configurable via variables
- Use the provided files:
  - `main.tf`
  - `variables.tf`
  - `outputs.tf`
  - `versions.tf`
  - `terraform.tfvars.example`

### Expected Resource Scope
A minimal but production-minded foundation should include:
- `aws_vpc`
- `aws_subnet` resources for two public subnets
- `aws_internet_gateway`
- `aws_route_table`
- `aws_route`
- `aws_route_table_association`
- `aws_security_group`

### Assumptions
- You do not need to launch an EC2 instance.
- You do not need to configure remote state.
- You do not need CI/CD for this exercise.
- Your code should be valid Terraform and ready for `terraform init`, `terraform fmt`, and `terraform validate`.

## Evaluation Criteria
Your submission will be evaluated on:

1. **Correctness**
   - Required AWS resources are defined properly
   - Variables and outputs work as expected

2. **DevOps Fundamentals**
   - Good infrastructure-as-code structure
   - Sensible parameterization
   - Clear and maintainable tagging

3. **Code Quality**
   - Readable formatting
   - Clear naming
   - Simple, junior-appropriate implementation

4. **Practicality**
   - Solution is realistic for a Junior Devops Engineer
   - Can be completed within the intended 90-minute timeframe

## Submission Instructions
1. Complete the Terraform files in the provided project.
2. Run:
   - `terraform fmt -recursive`
   - `terraform validate`
3. Submit the completed project files.
4. Include a short note describing:
   - what you implemented
   - any assumptions you made
   - anything you would improve with more time
