Title: Multi-Factor Authentication (MFA) Implementation for AWS Cloud Account
 Introduction
 
This project demonstrates the setup of Multi-Factor Authentication (MFA) on an AWS account to enhance security by requiring a second verification step during login.

Cloud Platform Used
Amazon Web Services (AWS)

MFA Method Used
Authenticator App (Google Authenticator)

Tools Used
AWS Management Console
Google Authenticator (Mobile App)

Implementation Steps
1. Logged into AWS Management Console
2. Navigated to Security Credentials
3.Located Multi-Factor Authentication (MFA) section
4.Clicked Assign MFA Device
5.Selected Authenticator App
6.Installed Google Authenticator on mobile phone
7. Scanned QR code shown by AWS
8.Entered two consecutive verification codes
9.Successfully enabled MFA on the account

Test Results

Test 1: Login Without MFA
Result: Login requires MFA code after password entry
Test 2: Login With MFA
Result: Access granted after entering valid authentication code

Verification (YOU MUST COMPLETE THIS PART)
Replace this after you finish setup:
MFA Status: Enabled 
Account type used: IAM user / Rouser

Observation

MFA improves account security significantly
Password alone is not enough to access the account
Time-based codes change every few seconds for protection

Conclusion

MFA was implemented successfully on an AWS account, adding an extra layer of authentication and improving overall cloud security.
