# Activity-audit

Step 1: Login to AWS
1.	Open the AWS Management Console. 
2.	Sign in using your AWS account. 
3.	Search for S3. 
4.	Select Amazon S3. 

Step 2: Select the S3 Bucket
1.	Click Buckets. 
2.	Select the S3 bucket created in the previous experiment. 
3.	Record: 
o	Bucket name 
o	AWS Region 
o	Number/type of objects 
S3 bucket overview.:

<img width="833" height="387" alt="image" src="https://github.com/user-attachments/assets/8fe88844-c3a4-45f2-89d6-8e790d82ffc2" />




Step 3: Check Block Public Access
1.	Open the S3 bucket. 
2.	Select Permissions. 
3.	Locate Block public access (bucket settings). 
4.	Check Block all public access. 
Record:
•	ON → Secure configuration 
•	OFF → Potential public-access risk
 Block Public Access settings:


<img width="826" height="380" alt="image" src="https://github.com/user-attachments/assets/9a4f0332-eda8-4a6f-baa4-1e2914a4f5c7" />






Step 4: Check Bucket Versioning
1.	Select the Properties tab. 
2.	Locate Bucket Versioning. 
3.	Record whether it is: 
o	Enabled 
o	Disabled 
Security purpose
Versioning helps recover previous versions of objects after accidental deletion or modification.
 Bucket Versioning:


<img width="834" height="404" alt="image" src="https://github.com/user-attachments/assets/b3fd602b-7ee3-4665-aaea-a31248c44a13" />



Step 5: Check Default Encryption
1.	Stay in the Properties tab. 
2.	Locate Default encryption. 
3.	Record the encryption type. 
Possible configurations include:
•	SSE-S3 
•	SSE-KMS 
•	DSSE-KMS 
Security purpose
Encryption protects stored data from unauthorized disclosure.
Default Encryption:


<img width="816" height="414" alt="image" src="https://github.com/user-attachments/assets/bd98d327-6ac3-4a22-89e4-f8c9e3e0ea8d" />





Step 6: Check Bucket Policy
1.	Select Permissions. 
2.	Locate Bucket policy. 
3.	Check whether a bucket policy exists. 
Record:
•	Policy exists 
•	No policy 
Note
A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.
 Bucket Policy section:

<img width="832" height="406" alt="image" src="https://github.com/user-attachments/assets/29626f16-0931-412a-a4cc-6fc47f14853a" />




Step 7: Check Object Ownership and ACL
1.	In Permissions, locate Object Ownership. 
2.	Record the current configuration. 
A common secure configuration is:
Bucket owner enforced
This means:
•	ACLs are disabled. 
•	Objects are owned by the bucket owner. 
•	Access is controlled using policies. 
Object Ownership:


<img width="833" height="408" alt="image" src="https://github.com/user-attachments/assets/719d5b91-3ee4-42d4-89f6-048feadd2862" />


Step 8: Check Server Access Logging
1.	Go to Properties. 
2.	Locate Server access logging. 
3.	Record whether it is: 
o	Enabled 
o	Disabled 
Security purpose
Logging helps investigate suspicious or unauthorized access to the bucket.
Server Access Logging:


<img width="826" height="410" alt="image" src="https://github.com/user-attachments/assets/41f7c73c-89ff-422a-8a32-4717d72d5292" />
