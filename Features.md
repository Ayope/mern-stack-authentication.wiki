# Authentication : 
**`Login:`** User can access application features based on his role by providing his email and password. <br>
**`Register:`** User can create an account in the application by providing his credentials (Name, Email, Password, Image, PhoneNumber, address, role). <br>
**`verify account:`** User can verify his account to confirm that the email provided is his. <br>
**`forgot password:`** If the user forgets his email user can provide his email and the app will send a mail with the reset password link. <br>
**`reset password:`** User can access a page from the link in his email a reset password page where he provides a new password and a confirmed password in order to change his password. <br>
**`Logout:`** After the user logs in the user can click on the logout button in order to end his session on the application and go back to the login page. <br>

# Security: 
**`JSON web token:`** The application use jwt for verification of user operation using the package [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)