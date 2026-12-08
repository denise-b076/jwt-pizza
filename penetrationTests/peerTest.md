# Penetration Testing
## Self Attacks
### Spencer
Date: December 4, 2026 \
Target: pizza.spencerhill.click \
    	Classification: Identification and Authentication Failures \
    	Severity: 2 \
    	Description: Authentication bypass using empty password \
    	Images: ![Spencer's first self attack result](./images/selfAttack1_Spencer.png) \
Corrections: Verify password on the backend, including checking to make sure the length isn't zero. 

Date: December 4, 2026 \
    	Target: pizza.spencerhill.click \
    	Classification: Security \ Misconfiguration \
    	Severity: 3 \
    	Description: Authentication using publicly documented default administrator credentials \
    	Images: ![Spencer's second self attack result](./images/selfAttack2_Spencer.png) \
    	Corrections: Remove or change all default accounts and passwords.

Date: December 4, 2026 \
    	Target: pizza.spencerhill.click \
    	Classification: Broken Access Control \
    	Severity: 3 \
Description: Authenticated user with diner privileges was able to delete a franchise through API despite lacking administrative authorization. \
    	Images: ![Spencer's third self attack result](./images/selfAttack3_Spencer.png) \
    	Corrections: Enforce authorization checks on all franchise management endpoints.

Date: December 4, 2026 \
    	Target: pizza.spencerhill.click \
    	Classification: Insecure Design \
    	Severity: 2 \
Description: Purchased pizza for negative total price by modifying the order data submitted to the API \
    	Images: ![Spencer's fourth self attack result](./images/selfAttack4_Spencer.png) \
    	Corrections: Move prices to the backend to prevent price tampering. 

Date: December 4, 2026
    	Target: pizza.spencerhill.click \
    	Classification: Mishandled Exceptions \
    	Severity: 1 \
    	Description: The application returned raw MySQL error information to the client \
    	Images: ![Spencer's fifth self attack result](./images/selfAttack5_Spencer.png) \
Corrections: Convert to parameterized statements / return generic error messages rather than raw database exceptions

### Denise
Date:  December 2, 2026 \
Target: pizza.puroguramu.click \
Classification: Insecure Design \
Severity: 2 - Medium \
Description: Price of pizza was edited to be negative, taking bitcoin from the store \
Images: ![Denise's first self attack result](./images/success_price_change_Denise.png) \
Corrections: Prices of pizzas are now referenced from the database, not sent by the user in an order request.

Date:  December 3, 2026 \
Target: pizza.puroguramu.click \
Classification: Injection \
Severity: 1 - Low \
Description: Admin email was changed via SQL injection, so admin can no longer access the account. \
Images: ![Denise's second self attack result, part 1](./images/SQL_success_1_Denise.png) \
![Denise's second self attack result, part 1](./images/SQL_success_2_Denise.png) \
Corrections: Changed database user update functionality to sanitize user inputs before creating the update query.
 
Date:  December 3, 2026 \
Target: pizza.puroguramu.click \
Classification: Identification and Authentication Failures \
Severity: 3 - High \
Description: Brute force revealed a weak admin password and gave full admin functionality to the attacker. \
Images: ![Denise's third self attack result](./images/admin_success_Denise.png) \
Corrections: Changed the admin password to a long passphrase. 

Date:  December 3, 2026 \
Target: pizza.puroguramu.click \
Classification: Identification and Authentication Failures \
Severity: 2 - Medium \
Description: Brute force revealed weak franchisee password and gave full franchisee functionality for the ‘pizza franchise’ to the attacker. \
Images: ![Denise's fourth self attack result](./images/franchisee_success_Denise.png) \
Corrections: Changed the existing franchisee password to a long passphrase.
 
Date:  December 3, 2026 \
Target: pizza.puroguramu.click \
Classification: Broken Access Control \
Severity: 3 - High \
Description: Allowed an unauthenticated, non-admin and non-franchisee user to delete franchises. \
Images: ![Denise's fifth self attack result, part 1](./images/delete_success_1.png) \
![Denise's fifth self attack result, part 2](./images/delete_success_2.png) \
![Denise's fifth self attack result, part 3](./images/delete_success_3.png)
Corrections: Added authentication and role requirements to franchise deletion. 

## Peer Attacks
### Spencer
Date: December 7, 2026 \
Target: https://pizza.puroguramu.click/ \
Classification: Mishandled Exception \
Severity: 0 \
Description: Attempted to get an error message by malforming SQL query to get system information such as the type of database. \
Images: ![Spencer's first peer attack result](./images/peerAttack1_Spencer.png) \
Corrections: Attack failed; no corrections needed.

Date: December 7, 2026 \
Target: https://pizza.puroguramu.click/ \
Classification: Security Misconfiguration \
Severity: 0 \
Description: Attempted to login using the default admin credentials. \
Images: ![Spencer's second peer attack result](./images/peerAttack2_Spencer.png) \
Corrections: Attack failed; no corrections needed.

Date: December 7, 2026 \
Target: https://pizza.puroguramu.click/ \
Classification: Identification and Authentication Failures \
Severity: 0 \
Description: Attempted to login with an empty password using a curl command. \
Images: ![Spencer's third peer attack result](./images/peerAttack3_Spencer.png) \
Corrections: Attack failed; no corrections needed. \

Date: December 7, 2026 \
Target: https://pizza.puroguramu.click/ \
Classification: Broken Access Control \
Severity: 0 \
Description: Attempted to delete a franchise through curl commands with a diner account. \
Images: ![Spencer's fourth peer attack result](./images/peerAttack4_Spencer.png) \
Corrections: Attack failed; no corrections needed.

Date: December 7, 2026 \
Target: https://pizza.puroguramu.click/ \
Classification: Insecure Design \
Severity: 0 \
Description: Attempted to purchase a pizza with a negative price using curl commands. \
Images: ![Spencer's fifth peer attack result](./images/peerAttack5_Spencer.png) \
Corrections: Attack failed; no corrections needed.

##Denise
Date: December 7, 2026 \
Target: pizza.spencerhill.click \
Classification: Injection \
Severity: 0 - Unsuccessful \
Description: Attempted to inject SQL into the user update menu to change the admin password \
Images: ![Denise's first peer attack result](./images/SQL_Injection_Denise.png) \
Corrections: None, attack was unsuccessful 

Date: December 7, 2026 \
Target: pizza.spencerhill.click \
Classification: Identification and Authentication Failures \
Severity: 0 - Unsuccessful \
Description: Attempted to brute force login to admin profile using default auth and common passwords. \
Images: ![Denise's second peer attack result](./images/Brute_force_Denise.png)
Corrections: None, attack was unsuccessful

Date: December 7, 2026 \
Target: pizza.spencerhill.click \
Classification: Identification and Authentication Failures \
Severity: 0 - Unsuccessful \
Description: Attempted to gain admin token with empty password login \
Images: ![Denise's third peer attack result](./images/Missing_password_Denise.png) \
Corrections: None, attack was unsuccessful

Date: December 7, 2026 \
Target: pizza.spencerhill.click \
Classification: Broken Access Control \
Severity: 0 - Unsuccessful \
Description: Attempted to delete a franchise as an unauthenticated user, and as an authenticated diner \
Images: ![Denise's fourth peer attack result](./images/delete_franchises_Denise.png)
Corrections: None, attack was unsuccessful

Date: December 7, 2026 \
Target: pizza.spencerhill.click \
Classification: Insecure Design \
Severity: 0 - Unsuccessful \
Description: Attempted to edit the price of a pizza to take bitcoin from the store \
Images: ![Denise's fifth peer attack result](./images/change_price_Denise.png)
Corrections: None, attack was unsuccessful

## Summary of Learnings
Penetration testing is crucial to understanding the boundaries of your application’s vulnerabilities and error handling. It allows you to make mistakes within a testing development environment before someone else takes advantage of those vulnerabilities in the production environment. It requires a good understanding of your code and endpoints, but is worth taking the time to do even if you have no serious vulnerabilities as it forces you to get to know your codebase. Unknown vulnerabilities you didn’t intend to attack can also present themselves so long as the testing is effective. Even ‘small’ openings for attacks can be devastating to your website and its clientele, if not found, such as negative prices. Doing your own penetration testing and getting advice/penetration testing from a trusted peer is important to not let any vulnerabilities through the cracks.
