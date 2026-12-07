# IAM
# EXPERIMENT NO. 6
# Name : JEEVITHA K
# Register number: 212225040149
# Date : 07.12.2026

## Login into AWS and Implement Identity Management Using Amazon IAM

### Aim
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

### Requirements
- AWS Account
- Internet connection
- Web browser
- Amazon S3 bucket

### Procedure

**Step 1: Login to AWS Management Console**

1. Open a web browser.
2. Go to the AWS Management Console.
3. Sign in using the AWS account credentials.
4. Search for IAM using the AWS search bar.
5. Open IAM (Identity and Access Management).

**Step 2: Create an IAM Group**

1. In the IAM dashboard, select User groups from the left-side menu.
2. Click Create group.
3. Enter the group name: `cloudSecurity_2026`.
4. Do not add users at this stage if the user will be created separately.
5. Click Create user group.

The group `cloudSecurity_2026` is now created.


<img width="1917" height="1021" alt="Screenshot 2026-12-07 200644" src="https://github.com/user-attachments/assets/a8b5ddf8-60b3-43b0-878d-592a5a26ae87" />

**Step 3: Attach an IAM Policy to the Group**

1. Open the `cloudSecurity_2026` group.
2. Select the Permissions tab.
3. Click Add permissions.
4. Select Attach policies directly.
5. Search for `AmazonS3ReadOnlyAccess`.
6. Select the checkbox for AmazonS3ReadOnlyAccess.
7. Click Next and then Add permissions.

The group now has read-only access to Amazon S3.

<img width="1917" height="1012" alt="Screenshot 2026-12-07 200806" src="https://github.com/user-attachments/assets/6355a018-4a44-449a-a81f-3c819c9d475d" />

<img width="1916" height="1071" alt="Screenshot 2026-12-07 200855" src="https://github.com/user-attachments/assets/a0e26155-7578-4294-9842-26c9a75baa9e" />


**Step 4: Create an IAM User**

1. From the IAM navigation menu, select Users.
2. Click Create user.
3. Enter the username: `student01`.
4. Click Next.

<img width="1917" height="1028" alt="Screenshot 2026-12-07 201118" src="https://github.com/user-attachments/assets/99258e92-9e64-4d48-911b-487088149a9f" />

**Step 5: Add the User to the IAM Group**

1. On the Permissions page, select Add user to group.
2. Select `cloudSecurity_2026`.
3. Click Next.
4. Review the configuration.
5. Click Create user.

The user is now a member of the `cloudSecurity_2026` group.

**Step 6: Verify User Permissions**

1. Open IAM → Users.
2. Click `student01`.
3. Open the Permissions tab.
4. Verify that the following policy is displayed: `AmazonS3ReadOnlyAccess`.
5. Check the Attached via column.
6. It should indicate that the policy is attached through Group: `cloudSecurity_2026`.

This demonstrates the following permission hierarchy:

```text
student01
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access
```
<img width="1907" height="1028" alt="Screenshot 2026-12-07 201234" src="https://github.com/user-attachments/assets/b940ecd7-d6bd-44bb-b987-0a48f462e98a" />

**Step 7: Enable Console Access**

Initially, console access for `student01` may be disabled.

1. Open IAM → Users → student01.
2. Select Security credentials.
3. Locate Console access / AWS Management Console access.
4. Enable console access.
5. Create a console password for `student01`.
6. Complete the configuration.

<img width="1917" height="1023" alt="Screenshot 2026-12-07 201317" src="https://github.com/user-attachments/assets/cbe0c4a7-1e6d-4f6d-8866-323f633b281f" />


**Step 8: Obtain the AWS Account ID**

The IAM user login requires the AWS account ID.

1. Your AWS account ID is a 12-digit number.
2. It can be found in the AWS account information.
   

<img width="1917" height="1023" alt="image" src="https://github.com/user-attachments/assets/1eadea2c-2ad3-4ae0-a345-fe778340dafa" />


**Step 9: Login as the IAM User**

1. Sign out from the current AWS administrator/root session.
2. Open a new browser window or Incognito/Private window.
3. Open the AWS sign-in page.
4. Select IAM user login.
5. Enter the AWS account ID.
6. Enter the IAM username: `student01`.
7. Enter the password created in Step 7.
8. Click Sign in.

<img width="1917" height="1070" alt="Screenshot 2026-12-07 202224" src="https://github.com/user-attachments/assets/a14a84da-b14d-425f-b485-1c361501bd72" />


**Step 10: Verify Amazon S3 Access**

1. After logging in as `student01`, search for S3.
2. Open Amazon S3.
3. Select General purpose buckets.
4. Verify that the previously created S3 bucket is visible.
5. Open the bucket.
6. Verify that the user can view the bucket and its objects.

This confirms that the IAM policy is providing S3 read access.

<img width="1917" height="1030" alt="Screenshot 2026-12-07 202316" src="https://github.com/user-attachments/assets/85ad91f3-6164-44d8-a474-746608bd01cf" />


**Step 11: Verify Least-Privilege Access**

The user `student01` has been assigned:

`AmazonS3ReadOnlyAccess`

Therefore, the user should have read access but should not have permission to perform S3 write/delete operations.

For testing:

1. Open the S3 bucket as `student01`.
2. Observe the available operations.
3. Do not delete any existing object.
4. If you test an upload operation, do not use an important file.
5. The actual permission check occurs when AWS attempts the S3 operation.
6. A read-only user should receive an Access Denied response for unauthorized write/delete operations.

<img width="1917" height="1078" alt="Screenshot 2026-12-07 202419" src="https://github.com/user-attachments/assets/217e417f-d79a-4e6e-9f0c-a3121a76b080" />




### Result

Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.
