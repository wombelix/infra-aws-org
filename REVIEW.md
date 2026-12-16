<!--
SPDX-FileCopyrightText: 2026 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: Apache-2.0
-->

# Security and best practice review

Review date: 2026-12-16. Focus: security, exposure to attacks, risk of unexpected
spend and AWS best practices.

## Table of Contents

* [Scope](#scope)
* [How to use this document](#how-to-use-this-document)
* [Background](#background)
* [Decisions taken during the review](#decisions-taken-during-the-review)
* [Finding index](#finding-index)
* [High findings](#high-findings)
* [Medium findings](#medium-findings)
* [Low findings](#low-findings)
* [Accepted risks and rejected options](#accepted-risks-and-rejected-options)
* [Open checks](#open-checks)
* [Suggested order of work](#suggested-order-of-work)
* [How the facts were verified](#how-the-facts-were-verified)
* [Check commands](#check-commands)

## Scope

Three repositories were read. Line numbers refer to these commits.

| Repository | Commit | Role |
| --- | --- | --- |
| `infra-aws-org` (this repo) | `17b77dc` | Management account, SCPs, RCPs, org policies, budget |
| `infra-automation` | `32bd74b` | Automation account, OpenTofu backend, KMS key |
| `git-repo-mgmt` | `182990e` | OpenTofu code that creates repos, roles and accounts |

`infra-aws-org` was read in full. The other two were read where they connect
to this repo. They did not get a full review.

No AWS access was available. All statements about deployed state come from
the code. Everything that needs a look at the live accounts is listed in
[Open checks](#open-checks).

## How to use this document

* Each finding has an ID, the affected files with line numbers, the problem,
  the evidence, a fix plan and a source.
* Fix one finding per change. Follow the workflow in
  [Check commands](#check-commands).
* Code snippets are drafts. None of them was deployed or tested.
* Line numbers drift. If a line does not match, search for the `Sid` or the
  resource name that the finding mentions.
* Severity: High means a path to full control or to all state data, or a
  missing base control. Medium means a control that does not do what its name
  says, or a clear gap. Low means cleanup, consistency and small hardening.

## Background

### Target state

* Strong security and usage limits for all member accounts.
* Low risk of unexpected spend. Only serverless, scale to zero, pay per use
  services without commitment.
* Regions `eu-central-1` and `eu-west-1`. `us-east-1` only for global
  services where needed.

### Identifiers

| Item | Value |
| --- | --- |
| Organization ID | `o-37w8eaobo2` |
| Root ID | `r-lp71` |
| Management account | `992382651568` |
| Automation account | `992382418145`, in OU `Shared` |
| OU `Projects` | `ou-lp71-146074dn` |
| OU `Suspended` | `ou-lp71-1e888z5z` |
| OU `Shared` | `ou-lp71-wm2kswcj` |
| Home region of all stacks | `eu-central-1` |

### How the parts work together

1. This repo is deployed by CloudFormation Git sync from the GitHub repo
   `wombelix/infra-aws-org`, branch `main`. Each `stack-deployment-*.yaml`
   file is one stack. Git sync deploys every push with the role
   `CustomerServiceRoleForCloudformationInfraAWSOrg`.
2. The stack `iam-cfn-roles` holds that role and the Git sync role. It is
   deployed by hand with `task iam-cfn-roles:deploy`. Git sync does not
   manage it.
3. `git-repo-mgmt` runs OpenTofu in GitHub Actions. It assumes
   `GitRepoMgmtRole` in the automation account through GitHub OIDC. From
   there it assumes `AccountVendingRole` in the management account.
4. `AccountVendingRole` creates one account per repository in the `Projects`
   OU and creates a stack instance of the `ProjectRole` StackSet in it.
5. The StackSet creates `<repo>-ProjectRole` with `AdministratorAccess`.
   Only `GitHubOIDC-<repo>-ResourceAccess` in the automation account can
   assume it.
6. OpenTofu state for all repos is stored in one S3 bucket in the automation
   account, with a DynamoDB lock table and one KMS key.

### Facts about the platform that the findings rely on

* SCPs do not affect users or roles in the management account. Source:
  <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
* RCPs do not affect resources in the management account. Neither SCPs nor
  RCPs restrict service-linked roles. Source:
  <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html>
* The effective permission in a member account is the intersection of all
  SCPs above it. The region SCP and the cost SCP are both attached to the
  root, so a service must pass both.
* A condition with a negated operator, such as `StringNotEquals`, is true
  when the condition key is not in the request. A condition with
  `StringEquals` is false in that case.
* Policy sizes are far below the limit. The root SCP has 3721 characters
  minified. The script is in
  [How the facts were verified](#how-the-facts-were-verified).

## Decisions taken during the review

These were agreed with the repository owner on 2026-12-16.

| Topic | Decision |
| --- | --- |
| Organization CloudTrail trail | Add it. A few cents per month are fine. |
| CloudFormation role | Scope the IAM statements to named roles and add a permissions boundary. |
| GitHub `main` | Ruleset without force push and deletion, signed commits required. |
| Commit signing | Sign with the OpenPGP key on the YubiKey, add a touch policy. |
| YubiKey as GitHub security key | To consider. TOTP and GitHub Mobile are active today. |
| Post-quantum risk of the RSA key | Watch item, no action. |
| State backend trust by role name | Fix in `infra-automation` first, then reserve the names here. |
| `git-repo-mgmt` push and movable refs | Include as cross-repo finding. |
| Budget action with SCP | Rejected. Alerts stay. |
| Resource perimeter SCP | Not now. Much work for low gain. |
| `sts:*` in the region exemption | Not added. The strict state stays. |
| Short service allow list | Intended since commit `b51ac13`. Add services on demand. |
| `ce:*` and `budgets:*` denied in member accounts | Intended. One payer account. |

## Finding index

| ID | Severity | Title | Repo |
| --- | --- | --- | --- |
| H1 | High | A push to `main` gives full control of the management account | this |
| H2 | High | State backend trusts role names from any org account | all three |
| H3 | High | No organization CloudTrail trail | this |
| H4 | High | A push to `git-repo-mgmt` controls vending, roles and tokens | `git-repo-mgmt` |
| M1 | Medium | S3 Block Public Access SCP statement uses keys that do not exist | this |
| M2 | Medium | `EnforceEncryption` RCP adds breakage and no protection | this |
| M3 | Medium | `DenyS3PublicAccess` RCP covers only part of what its name says | this |
| M4 | Medium | KMS statement with an alias ARN grants nothing | this |
| M5 | Medium | Region exemption list is out of step with the allow list | this |
| M6 | Medium | CloudFormation role trust and permissions are too wide | this |
| M7 | Medium | Mirror workflow uses a movable ref with an OIDC token | all three |
| M8 | Medium | StackSet stacks in project accounts are not protected | this |
| M9 | Medium | Cost gaps inside allowed services | this |
| L1 | Low | Comments that contradict the code | this |
| L2 | Low | Tag policy is not enforced and one stack violates it | this |
| L3 | Low | Statements without effect today | this |
| L4 | Low | Hardcoded OIDC thumbprint | this, `infra-automation` |
| L5 | Low | Inconsistent `DeletionPolicy` and stack tags | this |
| L6 | Low | EC2 declarative policy can be stricter | this |
| L7 | Low | Checks do not run in CI | all three |
| L8 | Low | Vending role details | this |
| L9 | Low | MFA statement exempts roles by name | this |
| L10 | Low | Wide entries in the service allow list | this |
| L11 | Low | RCP action lists lag behind the supported services | this |
| L12 | Low | Cost anomaly threshold is a percentage only | this |
| L13 | Low | Suspended accounts keep costing money | this |
| L14 | Low | No IAM Access Analyzer for external access | this |
| L15 | Low | Glacier transition for old state versions | `infra-automation` |
| L16 | Low | Account and org IDs are public | all three |

## High findings

### H1 A push to main gives full control of the management account

Where:

* `cfn/iam-cfn-roles.yaml:136-150`, statement `IAMRoleManagement`
* `cfn/iam-cfn-roles.yaml:124-135`, statement `IAMOIDCProviderManagement`
* GitHub repo `wombelix/infra-aws-org`, branch `main`

Problem: Git sync deploys every push to `main` without approval. The
execution role may create, change and delete any IAM role with inline
policies, on `Resource: "*"`, without a permissions boundary. That includes
its own role. A template pushed to `main` can therefore create a role with
any policy and any trust, or widen the CloudFormation role. SCPs and RCPs do
not apply in the management account, so nothing limits such a role.

At review time nothing protected `main` besides the GitHub account login
(password, TOTP, GitHub Mobile) and the SSH key. That key is an OpenPGP RSA
key on a YubiKey, used for SSH through gpg-agent. Commits are not signed.

Attack paths:

* A stolen GitHub web session or token changes `main` without the SSH key.
* A process on the workstation pushes while the YubiKey is plugged in and
  the PIN is unlocked.
* Phishing of password and TOTP code gives account access.

Fix plan, AWS side, in `cfn/iam-cfn-roles.yaml`:

1. Replace `Resource: "*"` in `IAMRoleManagement` with the roles that the
   stacks manage:
   `arn:aws:iam::${AWS::AccountId}:role/AccountVendingRole` and
   `arn:aws:iam::${AWS::AccountId}:role/OpenTofuRemoteBackendAccessRole`.
   Drop the second one if M4 ends with deleting that role.
2. Replace `Resource: "*"` in `IAMOIDCProviderManagement` with
   `arn:aws:iam::${AWS::AccountId}:oidc-provider/token.actions.githubusercontent.com`.
3. Add a managed policy to the `iam-cfn-roles` stack as permissions
   boundary. It allows only what the two roles need: the Organizations and
   CloudFormation actions of `AccountVendingRole` (`cfn/iac.yaml:275-340`)
   and the backend actions of `OpenTofuRemoteBackendAccessRole`
   (`cfn/iac.yaml:114-139`).
4. Add the condition `iam:PermissionsBoundary` with the ARN of that policy
   to the statement for `iam:CreateRole`, `iam:PutRolePolicy`,
   `iam:DeleteRolePolicy` and `iam:UpdateAssumeRolePolicy`. Do not grant
   `iam:DeleteRolePermissionsBoundary` or `iam:PutRolePermissionsBoundary`.
   The pattern is already used in `infra-automation/cfn/iac.yaml:461-531`.
5. Set `PermissionsBoundary` on both roles in `cfn/iac.yaml`.
6. Deploy with `task iam-cfn-roles:diff` and `task iam-cfn-roles:deploy`.
   Then push an unrelated small change and check that Git sync still works.

What stays after this fix: a push can still change every SCP, RCP and org
policy. That is the purpose of the repo. So the GitHub side remains the
main control.

Fix plan, GitHub side, for all three repos:

1. Create a ruleset for `main` with the rules "Restrict deletions", "Block
   force pushes" and "Require signed commits". Source:
   <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets>.
   Not confirmed: that rulesets are available for these repos on the
   current GitHub plan. Check in the repo settings.
2. Add the OpenPGP public key to the GitHub account as GPG key. Then
   configure signing:

   ```bash
   git config --global user.signingkey <KEY-ID>
   git config --global commit.gpgsign true
   ```

   Source: <https://developers.yubico.com/PGP/Git_signing.html>
3. PIN prompts: the YubiKey signature PIN policy decides if the PIN is
   asked for every signature or once per session. Check and set it:

   ```bash
   ykman openpgp info
   ykman openpgp keys set-signature-policy once
   ```

   The exact syntax of the second command was not verified. The doc page
   names the command `set-signature-policy` with the values `always` and
   `once`. Check with `ykman openpgp keys --help`.
4. Set a touch policy for the signature and authentication keys. Each use
   then needs a physical touch, so a process on the workstation cannot use
   the YubiKey unnoticed. `cached` keeps a touch valid for 15 seconds.

   ```bash
   ykman openpgp keys set-touch sig cached
   ykman openpgp keys set-touch aut cached
   ```

   The command asks for the Admin PIN. The policies `fixed` and
   `cached-fixed` cannot be removed without deleting the private key, so
   start with `cached`. Source:
   <https://docs.yubico.com/software/yubikey/tools/ykman/OpenPGP_Commands.html>
5. Mirror workflow: the mirror pushes to Codeberg and GitLab. Check that
   signed commits and the ruleset do not break it.
6. To consider: add the YubiKey as security key for GitHub 2FA. GitHub
   recommends a fallback method next to a security key or passkey, so TOTP
   can stay. Source:
   <https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication>.
   Not verified from that page: a ranking of the 2FA methods.
7. Check the scope of the CodeConnections GitHub App installation. It
   should have access to the synced repos only.

Watch item: this key is RSA. A future quantum computer could forge
signatures and logins from that day on. It cannot use anything recorded
today, because this key is not used for encryption of stored data here. A
key swap fixes it when needed. Support for post-quantum keys in GitHub and
the YubiKey OpenPGP function was not checked.

### H2 State backend trusts role names from any org account

Where:

* `infra-automation/cfn/iac.yaml:166-196`, bucket policy statements
  `AllowOrganizationListBucket` and `AllowOrganizationStateAccess`
* `infra-automation/cfn/iac.yaml:218-237`, lock table resource policy
* `infra-automation/cfn/kms.yaml:45-61`, key policy statement
  `AllowOrganizationAccess`, and the same in `cfn/kms-replica.yaml:60-62`
* `cfn/scp.yaml:221-248`, statement `ProtectVendedBaseline`
* `git-repo-mgmt/terraform.tf:7-19`, client-side state encryption

Problem: the bucket, the lock table and the KMS key allow any principal in
the organization whose role name matches a pattern. The bucket policy
comment says that path limits come from the policies attached to the role.
A project admin has `AdministratorAccess` in a project account and decides
role names and role policies there. The Projects SCP does not reserve these
names.

| Role name in any org account | Bucket | Lock table | KMS key |
| --- | --- | --- | --- |
| `OpenTofuRemoteBackendAccessRole` | yes | yes | yes |
| `GitHubOIDC-<x>-ResourceAccess` | yes | yes | no |
| `GitHubOIDC-<x>-OpenTofuBackendAccess` | no | no | yes |
| `GitRepoMgmtRole` | no | no | yes |

A project account that creates `OpenTofuRemoteBackendAccessRole` with its
own policy can read and write every state file under `opentofu-states/`.
Client-side state encryption does not help, because it uses the same KMS
key and that key policy trusts the same name. State files can hold secrets
and decide what OpenTofu changes on the next run.

The RCP `EnforceOrgIdentities` does not block this, because the caller is
inside the organization.

Fix plan, step 1, in `infra-automation`:

1. Add `aws:PrincipalAccount` to the `StringEquals` block of all listed
   statements, with the automation and the management account ID:

   ```yaml
   Condition:
     StringEquals:
       aws:PrincipalOrgID: !Ref OrganizationId
       aws:PrincipalAccount:
         - !Ref AWS::AccountId
         - !Ref ManagementAccountId
   ```

   `cfn/kms.yaml` and `cfn/kms-replica.yaml` have no `ManagementAccountId`
   parameter yet. Add it.
2. Before the change, run open check C9 to find other accounts that use
   the backend today.
3. Remove the name `GitHubOIDC-*-OpenTofuBackendAccess` from both key
   policies if open check C9 shows no such role. `git-repo-mgmt` names its
   roles `GitHubOIDC-<repo>-ResourceAccess`
   (`git-repo-mgmt/modules/repos/locals.tf:34`).
4. If M4 ends with deleting `OpenTofuRemoteBackendAccessRole` in the
   management account, drop the management account ID again.

Fix plan, step 2, in this repo, as a second layer:

1. Add these resources to `ProtectVendedBaseline` in `cfn/scp.yaml`:

   ```yaml
   - 'arn:aws:iam::*:role/OpenTofuRemoteBackendAccessRole'
   - 'arn:aws:iam::*:role/GitHubOIDC-*'
   - 'arn:aws:iam::*:role/GitRepoMgmtRole'
   ```

2. The statement denies `iam:CreateRole` and all role changes on these
   names for everyone except `stacksets-exec-*`.
3. This SCP is attached to the `Projects` OU only. The automation account
   is in `Shared`, so its own roles are not affected.

Check after the fix: from a project account, create a role with one of the
names. The SCP must deny it. With the SCP detached in a test, a call to
`s3:GetObject` on the state bucket must be denied by the bucket policy.

### H3 No organization CloudTrail trail

Where: nothing in the three repos creates a trail. `cfn/scp.yaml:122-124`
protects trails, and `cfn/scp-cost.yaml:32-35` allows CloudTrail read
actions only.

Problem: without a trail, the only record is the event history. It holds 90
days per account and region and has no central copy. After an incident
there is no record across accounts, and none older than 90 days.

Cost: the first copy of management events is free. Only S3 storage is
charged. Source:
<https://aws.amazon.com/blogs/aws-cloud-financial-management/launch-controlling-aws-cloudtrail-costs-using-aws-kms-event-filtering/>

Fix plan:

1. First run open check C1 to confirm that no trail exists.
2. Add a stack with an S3 bucket and `AWS::CloudTrail::Trail` with
   `IsOrganizationTrail: true`, `IsMultiRegionTrail: true`, management
   events only, no data events, no Insights, no CloudWatch Logs. Each of
   the last three adds cost.
3. Bucket: lifecycle rule with expiry after 365 days, Block Public Access
   on, bucket policy for `cloudtrail.amazonaws.com` with `aws:SourceArn`
   of the trail, as in the CloudTrail docs for organization trails.
4. Decide the bucket account at implementation time:
   * Management account: one stack in this repo, no cross-account policy.
     RCPs do not apply there. This is the simpler option.
   * Automation account: keeps the management account smaller. The bucket
     is then subject to the RCPs. Fix M2 first, because `EnforceEncryption`
     may deny the writes of CloudTrail. Test the
     `EnforceConfusedDeputyProtection` statement with the trail too.
5. The CloudFormation role needs new permissions for this stack:
   `cloudtrail:*Trail*` actions on the trail ARN, S3 bucket actions on the
   bucket ARN, `iam:CreateServiceLinkedRole` for
   `cloudtrail.amazonaws.com`, and trusted access for CloudTrail in
   Organizations. Take the exact list from the CloudTrail docs and from
   the first failed deploy.
6. The trail is created in member accounts by a service-linked role. The
   cost SCP does not block that.

### H4 A push to git-repo-mgmt controls vending, roles and tokens

Where:

* `infra-automation/cfn/iac.yaml:417-438`, trust policy of
  `GitRepoMgmtRole`
* `infra-automation/cfn/iac.yaml:585-600`, access to forge tokens in SSM
* `git-repo-mgmt/.github/workflows/opentofu.yml:34-52`

Problem: `GitRepoMgmtRole` trusts
`repo:wombelix/git-repo-mgmt:ref:refs/heads/main`. The workflow runs
`tofu apply` on every push without approval. A push to `main` therefore
controls account vending, all `GitHubOIDC-*-ResourceAccess` roles, and the
tokens for GitHub, GitLab, Gitea and SourceHut in Parameter Store. Through
`AccountVendingRole` it can set any `RepoName` on a stack instance, which
moves the trust of a `ProjectRole` to another repo role.

The workflow also uses movable refs. Whoever can move such a ref runs code
with the OIDC token of this repo:

* `actions/checkout@v4`
* `aws-actions/configure-aws-credentials@v4`
* `opentofu/setup-opentofu@v1`
* `wombelix/params2env@main`

Fix plan:

1. Apply the GitHub side of H1 to `git-repo-mgmt`.
2. Pin every action to a full commit SHA, with the version as comment.
   Update the pins on purpose, for example with Dependabot or Renovate.
3. Pin `wombelix/params2env` to a release tag plus SHA.
4. To consider: a GitHub environment with a required reviewer for the
   apply job. With one maintainer this is a manual confirm step.

## Medium findings

### M1 S3 Block Public Access SCP statement uses keys that do not exist

Where: `cfn/scp.yaml:159-168`, statement
`DenyS3PutAccountPublicAccessBlockIfNotStrict`.

Problem: the statement uses the condition keys `s3:BlockPublicAcls`,
`s3:BlockPublicPolicy`, `s3:IgnorePublicAcls` and
`s3:RestrictPublicBuckets`. The AWS service reference lists none of them
for `s3:PutAccountPublicAccessBlock`. With `StringNotEquals` and a missing
key the condition is true. So the statement denies every call, including
one that turns all four settings on. Even with existing keys the logic
would be wrong: all four conditions in one block are combined with AND, so
one strict setting would be enough to pass.

Effect today: no principal in a member account can change the account
level setting. It fails closed, but it also blocks turning the setting on.

Fix plan:

1. Add an `AWS::Organizations::Policy` of type `S3_POLICY` to
   `cfn/policies.yaml`, attached to the root:

   ```yaml
   Content:
     s3_attributes:
       public_access_block_configuration:
         '@@assign': all
   ```

   Source:
   <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_s3_syntax.html>
2. Enable the policy type `S3_POLICY` on the root first. The CloudFormation
   role already has `organizations:EnablePolicyType`. Check the root with
   open check C3.
3. Remove the SCP statement. Organization level settings override account
   level settings, so the statement is no longer needed.
4. Verify in one member account that the four settings are reported as on.

### M2 EnforceEncryption RCP adds breakage and no protection

Where: `cfn/rcp.yaml:61-72`, statement `EnforceEncryption`.

Problem: the statement denies `s3:PutObject` when the request has no
`x-amz-server-side-encryption` header. Since 2023-01-05 S3 encrypts every
new object, with or without the header. Source:
<https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html>

So the rule adds no protection. It does break clients that rely on the
bucket default. The statement has no exception for AWS services, so service
writes without the header are denied too. The exception
`arn:aws:s3:::cf-templates-*/*` is a name pattern. Any account can create a
bucket with that prefix.

Fix plan:

1. Remove the statement.
2. Optional replacement with a present-day purpose: deny uploads with
   customer-provided keys (SSE-C). S3 disables SSE-C for new buckets since
   April 2026, and `s3:PutEncryptionConfiguration` can turn it back on.
   Source:
   <https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-s3-c-encryption-setting-faq.html>

   ```yaml
   - Sid: DenySSEC
     Effect: Deny
     Principal: '*'
     Action: 's3:PutObject'
     Resource: '*'
     Condition:
       'Null':
         's3:x-amz-server-side-encryption-customer-algorithm': 'false'
   ```

   The condition key is listed for `s3:PutObject` in the service reference.
3. After the change, upload one object without any header in a member
   account. It must work.

### M3 DenyS3PublicAccess RCP covers only part of what its name says

Where: `cfn/rcp.yaml:73-86`, statement `DenyS3PublicAccess`.

Problem:

* `s3:PutBucketPolicy` has no `s3:x-amz-acl` key. With `StringEquals` the
  statement never matches that action.
* `s3:PutObject` with a public ACL header is not in the action list.
* Grants through `x-amz-grant-*` headers are not covered.

Public access is blocked today by other controls: `EnforceOrgIdentities`
denies requests from outside the organization, and new buckets have ACLs
disabled by default.

Fix plan: after M1 is deployed, remove the statement. The organization
level Block Public Access policy covers ACLs and policies in one place.

### M4 KMS statement with an alias ARN grants nothing

Where: `cfn/iac.yaml:132-139`, statement `KMSAccess` of
`OpenTofuRemoteBackendAccessRole`.

Problem: the `Resource` is
`arn:aws:kms:*:<automation account>:alias/backend-encryption`. An alias ARN
as resource applies only to alias operations. Access to a KMS key by alias
needs a key ARN as resource plus `kms:ResourceAliases` or
`kms:RequestAlias`. Source:
<https://docs.aws.amazon.com/kms/latest/developerguide/alias-authorization.html>

Cross-account use of a KMS key needs an allow in its key policy and in the
identity policy of the caller. The identity side grants nothing here, so
the role cannot read or write the encrypted state.

Nothing in this repo uses the role. No OpenTofu code exists here. The trust
policy allows GitHub Actions of this repo on `main` and the Identity Center
admin role.

Fix plan:

1. Run open check C8 for the last-used date of the role.
2. If unused: delete `OpenTofuRemoteBackendAccessRole`, its policy and the
   backend parameters from `cfn/iac.yaml` and `stack-deployment-iac.yaml`.
   Check if `GitHubOIDCProvider` in the management account is still needed
   then. This also closes M7 for this repo and shrinks H1 and H2.
3. If used: replace the statement.

   ```yaml
   - Sid: KMSAccess
     Effect: Allow
     Action:
       - kms:Decrypt
       - kms:DescribeKey
       - kms:Encrypt
       - kms:GenerateDataKey*
     Resource: !Sub "arn:aws:kms:*:${AutomationAccountId}:key/*"
     Condition:
       ForAnyValue:StringEquals:
         kms:ResourceAliases: !Sub "alias/${OpenTofuRemoteBackendKMSKeyAlias}"
   ```

### M5 Region exemption list is out of step with the allow list

Where: `cfn/scp.yaml:33-80`, statement `DenyAllOutsideEU`, and
`cfn/scp-cost.yaml:27-57`, statement `DenyServicesNotAllowed`.

Problem: the `NotAction` list of the region statement comes from an older
AWS example. Both SCPs are attached to the root, so only services on both
lists work outside the two EU regions. Most entries of the region list are
denied by the cost SCP anyway and have no effect.

Entries with effect today: `health:*`, `iam:*`, `organizations:*`,
`support:*` and the four `s3:` account level actions. `budgets:*`, `ce:*`,
`cur:*` and `aws-portal:*` are on the list and are denied in the same SCP by
`DenyOrganizationLevelActions`.

Fix plan:

1. Reduce the `NotAction` list to the entries with effect.
2. Add a comment: a global service must be on this list and on the cost
   allow list to work in `us-east-1`.
3. `sts:*` stays off the list. See A3 for reason and symptom.
4. `cloudtrail:LookupEvents` for global service events needs `us-east-1`.
   Add it to the list if that view is wanted in member accounts.

### M6 CloudFormation role trust and permissions are too wide

Where: `cfn/iam-cfn-roles.yaml:22-28` and `34-123`.

Problem:

* The trust policy for `cloudformation.amazonaws.com` has no
  `aws:SourceAccount` condition. The Git sync role in the same file has
  one (`cfn/iam-cfn-roles.yaml:185-189`).
* `organizations:EnableAWSServiceAccess`, `DisableAWSServiceAccess`,
  `EnablePolicyType` and `DisablePolicyType` are granted on `*`. A push
  can turn off a policy type for the whole org.
* The stack actions in `CloudFormationManagement` are granted on all
  stacks. A service role needs them only for StackSets.
* `SNSTopicManagement` and `BudgetsManagement` are granted on `*`.

Fix plan:

1. Add to the trust policy:

   ```yaml
   Condition:
     StringEquals:
       aws:SourceAccount: !Ref AWS::AccountId
     ArnLike:
       aws:SourceArn: !Sub "arn:aws:cloudformation:${AWS::Region}:${AWS::AccountId}:stack/*"
   ```

   The CloudFormation docs describe these keys for its registry service
   roles. Source:
   <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cross-service-confused-deputy-prevention.html>.
   Not verified: that stack operations with a service role send
   `aws:SourceArn`. Test with `aws:SourceAccount` alone first.
2. Scope SNS to the topic `Notifications` and StackSet actions to the
   StackSets `ProjectRole` and `GitHubOIDCProvider`.
3. Use IAM last accessed data on the role to find unused actions, then
   remove them. Keep `EnablePolicyType` until M1 is deployed.
4. Deploy with `task iam-cfn-roles:deploy` and check every Git sync stack
   with a small change.

### M7 Mirror workflow uses a movable ref with an OIDC token

Where: `.github/workflows/mirror.yml:13-16`, and the same file in
`infra-automation` and `git-repo-mgmt`.

Problem: the job calls
`wombelix/build-helper-scripts/.github/workflows/mirror.yml@main` with
`id-token: write`. The token has the subject
`repo:wombelix/infra-aws-org:ref:refs/heads/main`. That matches the trust
policy of `OpenTofuRemoteBackendAccessRole` in the management account
(`cfn/iac.yaml:85-92`). Code on `main` of `build-helper-scripts` therefore
runs with the identity of this repo. In `git-repo-mgmt` the same applies to
`GitRepoMgmtRole`, and in `infra-automation` to `OpenTofuRemoteBackendRole`
and `OpenTofuStateEncryptionRole`.

Fix plan:

1. Pin the reusable workflow to a full commit SHA in all three repos.
2. Apply the GitHub side of H1 to `build-helper-scripts`.
3. Stronger option: add a condition on the claim `job_workflow_ref` to the
   trust policies, so only the intended workflow file can assume a role.
   Not verified: that IAM offers this claim as condition key for the
   GitHub provider. Check the IAM docs for OIDC condition keys first.
4. If M4 ends with deleting the role in the management account, the token
   of this repo has no role left to assume.

### M8 StackSet stacks in project accounts are not protected

Where: `cfn/scp.yaml:208-250`, policy `ProjectsServiceControlPolicies`.

Problem: the SCP protects the vended roles and the OIDC provider against
IAM calls. It does not protect the CloudFormation stacks that own them. The
stacks are named `StackSet-ProjectRole-*` and `StackSet-GitHubOIDCProvider-*`.

Not verified: what a project admin can reach through these stacks. If a
stack has a service role, `cloudformation:UpdateStack` and `DeleteStack` by
a project admin would run with that role. `stacksets-exec-*` is exempt from
`ProtectVendedBaseline`. Open check C10 answers this.

Fix plan: add a statement to the Projects SCP. It is cheap and closes the
question in both cases.

```yaml
- Sid: ProtectStackSetStacks
  Effect: Deny
  Action:
    - 'cloudformation:UpdateStack'
    - 'cloudformation:DeleteStack'
    - 'cloudformation:CreateChangeSet'
    - 'cloudformation:ExecuteChangeSet'
    - 'cloudformation:SetStackPolicy'
    - 'cloudformation:UpdateTerminationProtection'
  Resource: 'arn:aws:cloudformation:*:*:stack/StackSet-*'
  Condition:
    ArnNotLike:
      'aws:PrincipalArn': 'arn:aws:iam::*:role/stacksets-exec-*'
```

Check after the fix: park one account and remove one account through
`git-repo-mgmt`. StackSets must still be able to delete its instances.

### M9 Cost gaps inside allowed services

Where: `cfn/scp-cost.yaml:27-109`.

Problem: the allow list limits spend to a few services. Inside them, some
features have constant cost or a minimum duration. The list below came from
reading the action lists in the service reference. Prices were not checked.
Check the pricing page of each service before a decision.

| Service | Feature | Actions | Can an SCP block it |
| --- | --- | --- | --- |
| DynamoDB | Provisioned capacity mode | `CreateTable`, `UpdateTable` | No. No condition key for the billing mode. |
| DynamoDB | Point in time recovery | `UpdateContinuousBackups` | Yes |
| DynamoDB | On-demand backups | `CreateBackup` | Yes |
| DynamoDB | Export and import | `ExportTableToPointInTime`, `ImportTable` | Yes |
| DynamoDB | Contributor Insights | `UpdateContributorInsights` | Yes |
| KMS | Each customer key has a monthly price | `CreateKey`, `ReplicateKey` | Yes, but projects may need keys |
| KMS | Custom key stores | `CreateCustomKeyStore` | Yes |
| S3 | Storage classes with minimum duration | `PutObject` with `s3:x-amz-storage-class` | Partly. Lifecycle rules have no such key. |
| S3 | Storage Lens advanced metrics | `PutStorageLensConfiguration` | Yes |
| S3 | Replication | `PutReplicationConfiguration` | Yes, but `infra-automation` uses it |
| S3 | Transfer Acceleration | `PutAccelerateConfiguration` | Yes |
| S3 | Multi-Region Access Points | `CreateMultiRegionAccessPoint` | Yes |
| EventBridge | API destinations and connections | `CreateApiDestination`, `CreateConnection` | Yes |
| EventBridge | Global endpoints | `CreateEndpoint` | Yes |
| CloudFormation | Third-party extensions and hooks | `RegisterType`, `ActivateType` | Yes |

Fix plan:

1. Go through the table and decide per row: deny, allow, or accept.
2. Add the denies to `cfn/scp-cost.yaml` as own statements with a comment,
   like the existing ones.
3. The automation account is a member account. Do not deny what
   `infra-automation` uses: S3 replication, lifecycle transitions, KMS
   multi-region keys. Attach such denies to the `Projects` OU, or exempt
   the automation account.
4. DynamoDB provisioned mode stays possible. Record it as accepted, see A4.

## Low findings

### L1 Comments that contradict the code

* `cfn/policies.yaml:79` and the policy description say that child OUs can
  override the AI opt-out. The policy sets
  `@@operators_allowed_for_child_policies` to `@@none`, so they cannot.
  Fix the comment and the description.
* `cfn/budget.yaml:123` says "above $5 threshold". The expression is
  `ANOMALY_TOTAL_IMPACT_PERCENTAGE` greater or equal 10. Fix together with
  L12.
* `cfn/rcp.yaml:61-62` explains the `cf-templates-*` exception. It is
  removed with M2.

### L2 Tag policy is not enforced and one stack violates it

Where: `cfn/policies.yaml:16-77` and `stack-deployment-iac.yaml:19`.

* The tag policy has no `enforced_for` block. It reports non-compliance
  and blocks nothing. Decide if that is intended and say so in a comment.
* `stack-deployment-iac.yaml` sets `Purpose: IaC`. The policy allows
  `AWSOrg`, `Shared`, `Business`, `Personal` and `Experimental`. The stacks
  in `infra-automation` use `Purpose: IaC` too. Add `IaC` to the policy or
  change the stacks.
* The `environment` tag key has no
  `@@operators_allowed_for_child_policies`. The other three keys have it.

### L3 Statements without effect today

They are harmless. They make the policies longer and harder to read. For
each one: remove it, or keep it with a comment that it is a second layer
for the day the service is allowed.

* `cfn/scp.yaml:82-87`, `DenyDeleteDefaultCloudWatchLogGroups`: `logs` is
  not on the allow list.
* `cfn/scp.yaml:122-124`: CloudTrail write actions are not on the allow
  list. Keep these, they protect the trail from H3 if CloudTrail is
  allowed later.
* `cfn/scp.yaml:125`, `173-174`: `aws-portal:*` is a retired namespace.
* `cfn/scp.yaml:170-186`, `DenySensitiveActionsWithoutMFA`:
  `organizations:LeaveOrganization` is already denied without condition in
  line 120. See also L9.
* `cfn/scp.yaml:108-111`: the root user exceptions for `sqs:` have no
  effect, because `sqs` is not on the allow list. The central root session
  for an SQS queue policy cannot work in member accounts.
* `cfn/scp.yaml:196`, `198-202`: `s3:BypassGovernanceRetention`,
  `s3-object-lambda`, `glacier` and `backup` actions. The last three
  services are not on the allow list. Denying the bypass action has no use
  while retention cannot be set.
* `cfn/rcp.yaml:51-60`, `EnforceS3TlsVersion`: check if S3 still accepts
  TLS below 1.2. If not, remove it.

### L4 Hardcoded OIDC thumbprint

Where: `cfn/iac.yaml:73-74`, `cfn/iac.yaml:174-175` and
`infra-automation/cfn/iac.yaml:78-79`.

The thumbprint list is optional. Without it, IAM fetches the thumbprint,
and AWS verifies the provider with its trusted root CAs. Source:
<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc_verify-thumbprint.html>

Fix: remove `ThumbprintList`. Check the change set first, it must not
replace the provider.

### L5 Inconsistent DeletionPolicy and stack tags

* `cfn/iac.yaml:142-187`: `GitHubOIDCProviderStackSet` has no
  `DeletionPolicy: Retain`. `ProjectRoleStackSet` has it. A stack delete
  would remove the provider from all project accounts.
* `cfn/iac.yaml:67` and `78`: `GitHubOIDCProvider`,
  `OpenTofuRemoteBackendAccessRole` and `AccountVendingRole` have no
  `DeletionPolicy`. All Organizations policies have `Retain`. Decide per
  resource.
* `stack-deployment-scp-cost.yaml` has no `DoNotDelete: True` tag. The
  other five files have it.
* `cfn/iac.yaml:149-151`: `CAPABILITY_IAM` is not needed next to
  `CAPABILITY_NAMED_IAM`.

### L6 EC2 declarative policy can be stricter

Where: `cfn/policies.yaml:145-180`.

`image_block_public_access` and `snapshot_block_public_access` use
`block_new_sharing`. `block_all_sharing` also blocks what is shared
already. EC2 is not on the allow list, so the stricter value costs nothing.
Check the allowed values in the declarative policy syntax docs before the
change.

### L7 Checks do not run in CI

Where: `.pre-commit-config.yaml` and `.github/workflows/`.

The hooks run only on the workstation. Git sync deploys what is pushed.
Add a workflow that runs `pre-commit run --all-files` on push and pull
request, with pinned action SHAs and `contents: read` only. It does not
block the deploy, because Git sync does not wait for it. It shows a broken
push fast.

Stronger check to consider: IAM Access Analyzer policy validation for the
SCPs and RCPs. It needs AWS credentials in CI, which adds a new role and a
new trust. Decide if that is worth it.

### L8 Vending role details

Where: `cfn/iac.yaml:255-345`.

* By design, `AccountVendingRole` is admin over every project account. It
  sets `RepoName` per stack instance and so decides which repo role can
  assume `ProjectRole`. Document this in the README. See H4.
* `organizations:CreateAccount` has no condition key for the role name
  that is created in the new account. A caller can pass another name than
  `OrganizationAccountAccessRole`. The Projects SCP protects only that
  name. The trust of such a role is the management account, so the effect
  is small.
* `MoveAccountParents` includes the root. New accounts are created in the
  root and moved, so this is needed. Between creation and move, only the
  root SCPs apply.
* Role names are limited to 64 characters. `<repo>-ProjectRole` fails for
  repo names longer than 52 characters. Add a validation in
  `git-repo-mgmt`.

### L9 MFA statement exempts roles by name

Where: `cfn/scp.yaml:170-186`.

The statement exempts `AWSCloudFormationStackSetExecutionRole` and
`CloudFormationExecutionRole` in any account. A project admin can create
roles with these names. The exemption then covers `iam:DeleteUser` and
`iam:UpdateAccountPasswordPolicy`. IAM users cannot be created
(`cfn/scp.yaml:129-131`), so the effect is small. `aws:MultiFactorAuthPresent`
is not present for role sessions, so with `BoolIfExists` the deny applies
to all roles that are not exempt.

Fix: remove the statement, or reduce it to the Identity Center admin role
exemption and the two IAM actions.

### L10 Wide entries in the service allow list

Where: `cfn/scp-cost.yaml:30-57`.

* `organizations:*`: member accounts need read actions at most. Reduce to
  `organizations:Describe*` and `organizations:List*`.
* `sso:*`: `sso:CreateInstance` is denied in `cfn/scp.yaml:121`. Check
  which `sso:` actions member accounts need and reduce the entry.
* `ssm:*Parameter*` also matches `ssm:DescribeDocumentParameters`. That is
  a read action and harmless.
* `access-analyzer:ValidatePolicy` is not allowed. Some IaC tools and the
  console policy editor call it. Add it if the denial shows up.

### L11 RCP action lists lag behind the supported services

Where: `cfn/rcp.yaml:38-159`.

* `EnforceSecureTransport` covers five services. `EnforceOrgIdentities`
  covers many more. Use the same list in both.
* RCPs now support more services than the policy lists, for example
  `cloudwatch`, `budgets`, `signin`, `support`, `health`, `backup` and
  `codebuild`. Compare the lists with the docs page and with the AWS
  sample when a service is added to the cost allow list. Sources:
  <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html>
  and
  <https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/resource_control_policies>
* `cognito-identity:*` is in `EnforceConfusedDeputyProtection` and not in
  `EnforceOrgIdentities`. Compare with the AWS sample to see if that is on
  purpose.
* At most five RCPs can be attached to the root, and `RCPFullAWSAccess`
  counts as one. Two own RCPs are attached today.

### L12 Cost anomaly threshold is a percentage only

Where: `cfn/budget.yaml:122-143`.

The subscription alerts at 10 percent total impact. With spend near zero
that is a few cents. Combine it with an absolute amount, for example
impact of at least 5 USD or at least 10 percent. Check the expression
syntax in the `AWS::CE::AnomalySubscription` docs. Also note for the
README: budget data is updated up to three times a day, so an alert can be
8 to 12 hours late. Source:
<https://docs.aws.amazon.com/help-panel/cost-management/latest/console/hp-budget-details.html>

### L13 Suspended accounts keep costing money

Where: `cfn/scp.yaml:252-272`.

The deny-all SCP blocks API calls. Stored data, KMS keys and tables in a
parked account keep their cost. The SCP also blocks cleanup by anyone
except `stacksets-exec-*`. Add a step to the parking process in
`git-repo-mgmt`: empty the account before the move, or close it.

### L14 No IAM Access Analyzer for external access

An organization analyzer for external access reports resources that are
shared outside the org. It would act as a detective control next to the
RCPs. Check the price of external access analyzers first. Do not create
unused access analyzers, they are charged per role. If the price is zero,
add an analyzer with the organization as zone of trust in the management
account.

### L15 Glacier transition for old state versions

Where: `infra-automation/cfn/iac.yaml:104-106`.

Noncurrent state versions move to `GLACIER` after one day. That class has a
minimum storage duration, so deleting old versions early is charged. State
files are small. Check if the transition saves anything, or use expiry of
noncurrent versions.

### L16 Account and org IDs are public

The repos are public and contain the account IDs, the org ID, the OU IDs,
the bucket name, the connection ID and an email address. AWS does not treat
these as secrets. They help an attacker to aim. Record this as accepted, or
move the values to parameters outside the repo.

## Accepted risks and rejected options

### A1 Budget action with an SCP

Rejected. A budget action can attach an SCP to an OU when a threshold is
crossed. Source:
<https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html>

Reasons against it here: budget data is 8 to 12 hours late, an SCP blocks
only new API calls and does not stop storage or key cost, and it adds a
role and a policy to maintain. Budget alerts and anomaly alerts stay.

### A2 Resource perimeter SCP

Not now. An SCP with `aws:ResourceOrgID` would block access from org
identities to resources outside the org, for example a copy to an external
bucket. It needs an exception for each AWS-owned resource that a service
reads on behalf of the account, and each newly allowed service adds test
work. It helps only once someone already has admin in a project account.
Source:
<https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html>

Residual risk: a project admin or a stolen project credential can copy
data of that project to an external account.

### A3 No sts in the region exemption

The strict state stays. `sts:*` is on the cost allow list and not in the
`NotAction` list of `DenyAllOutsideEU`. Calls to the global endpoint
`sts.amazonaws.com` may be evaluated as `us-east-1` and denied in member
accounts. Not verified: which region `aws:RequestedRegion` reports for the
global endpoint.

Regional endpoints are the AWS recommendation. SDKs and the CLI released
after 2025-07-31 use them by default. Source:
<https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-endpoint-best-practices.html>

Symptom if a tool breaks: access denied on an `sts:` call with an explicit
deny in an SCP. Fix on the client: set the region, or set
`AWS_STS_REGIONAL_ENDPOINTS=regional`.

### A4 Allowed services have no spend cap

S3, DynamoDB, KMS, EventBridge and Parameter Store are pay per use without
a limit. DynamoDB provisioned mode cannot be blocked by an SCP. The alerts
are the only control, with up to 12 hours delay.

### A5 Management account is outside all SCPs and RCPs

Nothing in this repo limits the management account. Its protection is the
Identity Center login, the root user protection and H1. Keep workloads out
of this account. The open checks C4 to C7 cover its state.

## Open checks

None of these commands was run. Run them from a system with AWS access.
Use the management account unless stated. If a command fails on its
syntax, check it with `--help`.

C1, trails. Expected: empty list today, one organization trail after H3.

```bash
aws cloudtrail describe-trails --include-shadow-trails --region eu-central-1
```

C2, central root access. The owner states it is enabled and member root
credentials are removed. Expected: `RootCredentialsManagement` and
`RootSessions`.

```bash
aws iam list-organizations-features
```

C3, enabled policy types and attached policies.

```bash
aws organizations list-roots
aws organizations list-policies-for-target --target-id r-lp71 \
  --filter SERVICE_CONTROL_POLICY
aws organizations list-policies-for-target --target-id r-lp71 \
  --filter RESOURCE_CONTROL_POLICY
```

C4, root user of the management account. Expected: `AccountMFAEnabled` 1,
`AccountAccessKeysPresent` 0, no IAM users.

```bash
aws iam get-account-summary
aws iam list-users
```

C5, Identity Center. In the console under Settings, Authentication: MFA
must be required at every sign-in, with security keys or authenticator
apps. Check the session duration of the admin permission set.

```bash
aws sso-admin list-instances --region eu-central-1
```

C6, account level S3 Block Public Access in the management account. RCPs
and the SCPs do not cover it. Expected: all four values true. After M1 the
org policy sets it.

```bash
aws s3control get-public-access-block --account-id 992382651568
```

C7, enabled regions, trusted services and delegated admins.

```bash
aws account list-regions --region-opt-status-contains ENABLED ENABLING
aws organizations list-aws-service-access-for-organization
aws organizations list-delegated-administrators
```

C8, last use of the backend role in the management account, for M4.

```bash
aws iam get-role --role-name OpenTofuRemoteBackendAccessRole \
  --query Role.RoleLastUsed
```

C9, who uses the state backend, for H2. In every account outside the
automation account, look for roles with the trusted names. Also check
the accounts per OU.

```bash
aws iam list-roles \
  --query "Roles[?contains(RoleName,'OpenTofu') || starts_with(RoleName,'GitHubOIDC-')].RoleName"
aws organizations list-accounts-for-parent --parent-id ou-lp71-wm2kswcj
aws organizations list-accounts-for-parent --parent-id ou-lp71-146074dn
aws organizations list-accounts-for-parent --parent-id ou-lp71-1e888z5z
```

C10, service role of StackSet stacks, for M8. Run in one project account.
If `RoleARN` is set, the fix in M8 is needed. If it is empty, the fix is
still a useful second layer.

```bash
aws cloudformation describe-stacks --region eu-central-1 \
  --query "Stacks[?starts_with(StackName,'StackSet-')].[StackName,RoleARN]"
```

C11, Git sync connection. Then check in GitHub under Settings,
Applications which repos the AWS connector app can access.

```bash
aws codeconnections list-connections --region eu-central-1
```

C12, GitHub. Check under Settings, Password and authentication which 2FA
methods and which sessions are active. Check under Settings, Developer
settings which tokens exist and remove unused ones.

## Suggested order of work

1. Run the open checks C1 to C12 and note the results in this file.
2. H2 step 1 in `infra-automation`, then H2 step 2 here.
3. H1 GitHub side for all repos, then H1 AWS side together with M6.
4. M4, because its result shrinks H1, H2 and M7.
5. H4 and M7, pin all workflow refs.
6. M2, then H3.
7. M1, then M3.
8. M8, M5, M9.
9. Low findings, in any order.

## How the facts were verified

* AWS documentation, through the links in each finding.
* Condition keys and actions come from the public AWS service reference.
  To repeat the lookup for a service, replace `s3` with its prefix:

  ```bash
  curl -sS https://servicereference.us-east-1.amazonaws.com/v1/s3/s3.json \
    | jq '.Actions[] | select(.Name=="PutAccountPublicAccessBlock")'
  ```

  The field `ActionConditionKeys` lists all condition keys of an action.
* Policy sizes, minified, at the reviewed commit: `ServiceControlPolicies`
  3721, `ProjectsServiceControlPolicies` 858,
  `SuspendedServiceControlPolicies` 187, `DenyExpensiveServices` 1166,
  `ResourceControlPolicies` 1962, `RCPRestrictOIDCToApprovedProviders` 681.
  To repeat:

  ```bash
  ruby -ryaml -rjson -e '
  ARGV.each do |f|
    src = File.read(f).gsub(/!(Ref|Sub|GetAtt)\s+/, "")
    YAML.safe_load(src)["Resources"].each do |name, res|
      content = res.dig("Properties", "Content")
      next unless content
      puts "#{f} #{name} #{JSON.generate(content).length}"
    end
  end' cfn/scp.yaml cfn/scp-cost.yaml cfn/rcp.yaml
  ```

* History of the allow list: `git log -- cfn/scp-cost.yaml`. Commit
  `b51ac13` replaced the deny list with the allow list.
* Statements marked "Not verified" could not be confirmed from docs or
  code. Confirm them before acting on them.

## Check commands

The repo defines its checks in `.pre-commit-config.yaml`: whitespace and
YAML hooks, markdownlint, REUSE, gitleaks, cfn-lint, shellcheck and
actionlint. The commit message hook is commitizen.

```bash
pre-commit run --all-files
```

At the reviewed commit all hooks passed. Two hooks need Docker.

For a change to a Git sync stack: push, then watch the Git sync tab of the
stack. For the `iam-cfn-roles` stack:

```bash
task iam-cfn-roles:diff
task iam-cfn-roles:deploy
```

SCP and RCP changes take effect at once in all member accounts. The
management account is not affected by them, so a wrong policy can always be
fixed from there. Test a risky statement on one account or on the
`Projects` OU before it goes to the root.
