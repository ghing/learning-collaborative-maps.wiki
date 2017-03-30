This app has a simple authentication system that tries to balance protecting the system from unauthorized edits while making it easy for users to log in.

It is a [passwordless](https://medium.com/@ninjudd/passwords-are-obsolete-9ed56d483eb) authentication system that might be familiar to you if you've ever used magic sign-in links in Slack, but is likely a bit different than other login systems you've used.

Instead of having a password for your account, you are e-mailed a special link.  Clicking this link in your e-mail will log you in to the system.  This means that you don't have to create or remember a password for the learning collaborative map.  It also means that there's no risk of having a weak password, or the annoyance of typing a long password in on a mobile device.

## Login process

1. Visit the map at https://learning-collaborative-maps.herokuapp.com/.  You will be redirected to the login screen at https://learning-collaborative-maps.herokuapp.com/login.
2. Enter your e-mail address in the form and click the "Submit" button.
3. Check your e-mail for a login link.  It will have a subject of "Your login link" and contain a link that will look something like `https://learning-collaborative-maps.herokuapp.com/?token=7oGcZpE7RvtwQ2b4esafas28&uid=588fee33d1b1307adf9b8816`.
4. Click the link.  You'll be logged in and able to view the map.
5. This link will only work once.  You should stay logged-in for a number of days until the login session expires.  After that, you'll just have to repeat this process to get a new link!  