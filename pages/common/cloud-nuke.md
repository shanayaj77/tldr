# cloud-nuke

> Delete all resources in a cloud account.
> More information: <https://github.com/gruntwork-io/cloud-nuke>.

- Delete all resources in an AWS account (prompts for confirmation first):

`cloud-nuke aws`

- Preview which resources would be deleted without deleting anything:

`cloud-nuke aws --dry-run`

- List resources in an AWS account without deleting them:

`cloud-nuke inspect-aws`

- Delete all resources in specific regions only:

`cloud-nuke aws --region {{us-east-1}} --region {{us-west-2}}`

- Delete only specific resource types:

`cloud-nuke aws --resource-type {{ec2}} --resource-type {{s3}}`

- Delete only resources older than a given duration:

`cloud-nuke aws --older-than {{720h}}`

- Delete default VPCs and default security group rules:

`cloud-nuke defaults-aws`

- Delete all resources using filters from a configuration file:

`cloud-nuke aws --config {{path/to/config.yaml}}`
