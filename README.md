# Swagger
Swagger for the Apis


And Git hub solution:



In case if you face any issue with git like the below while installing using the below steps:


Git Solution for the below Problem: 

Username for 'https://github.com': skella_uhg
Password for 'https://skella_uhg@github.com':
remote: The 'optum-rx-pbm' organization has enabled or enforced SAML SSO.
remote: To access this repository, visit https://github.com/enterprises/uhg/sso?authorization_request=BON5MZLH7JXYTONA3TSQX3TIJEFYDA5PN5ZGOYLONF5GC5DJN5XF62LEZYD2BRECVVRXEZLEMVXHI2LBNRPWSZGORL7P6YFPMNZGKZDFNZ2GSYLML52HS4DFVNHWC5LUNBAWGY3FONZQ and try your request again.
fatal: unable to access 'https://github.com/optum-rx-pbm/ORxClientPortalServiceNowMS.git/': The requested URL returned error: 403
sumathi_kella@optum.com@LAMU0CM9WL6HGQH ORxClientPortalServiceNowMS %    


Steps to resolve:

Step 1 :            git config user.name “your_username"
Step 2:             git config credential.username “your_username"
Step 3:             git config user.password “your_git_classic_token"
Step 4 :            git config credential.userpassword “your_git_classic_token”
Step 5:             git pull

After giving this commands you will get the output like the below one

Password for 'https://skella_uhg@github.com': 
remote: The 'optum-rx-pbm' organization has enabled or enforced SAML SSO.
remote: To access this repository, visit https://github.com/enterprises/uhg/sso?authorization_request=BON5MZLIAKYXYC3VKFFW7A3IJGPZTA5PN5ZGOYLONF5GC5DJN5XF62LEZYD2BRECVVRXEZLEMVXHI2LBNRPWSZGORL7P6YFPMNZGKZDFNZ2GSYLML52HS4DFVNHWC5LUNBAWGY3FONZQ and try your request again.
fatal: unable to access 'https://github.com/optum-rx-pbm/ORxClientPortalServiceNowMS.git/': The requested URL returned error: 403

Now Click on the remote: To access this repository, Link.
 
