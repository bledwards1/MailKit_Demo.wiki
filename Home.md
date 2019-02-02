# How to send emails through Azure Web Apps using Google / Gmail

### Part I – Configuring Google to use App Passwords

Quick note before proceeding: This is not a ‘once and done’ secret or app generation concept, this is unique to the gmail address and will need to be done for each and every email address that you wish to send emails from.

Next, this sample uses the MailKit library. You can find more details about this here:


Step 1 – Login to your google account and setup your Google App Password through the security center.
https://gmail.com then click in the upper right on your avatar and click “Google Account”
 
![](https://msdnshared.blob.core.windows.net/media/2019/02/Gmail_Account_Display.png)

Click Security. If you already have 2 step verification and app passwords enabled, click on App Passwords to generate a new one. If you do not, then you will need to enable these to complete this walkthrough / guide.

![](https://msdnshared.blob.core.windows.net/media/2019/02/Google_Security_Display.png)

On the step below if you do not have 2 factor authentication enabled and verified with your phone, you will need to do that, first.

Next you will need to generate the password to use:

![](https://msdnshared.blob.core.windows.net/media/2019/02/Gmail_Security_Center.png)

Now to generate the actual password. Use whichever name you are comfortable with.
 
![](https://msdnshared.blob.core.windows.net/media/2019/02/Gmail_Security_Center_Generate_Code.png)

Take note of the password. It will look like this: 
 
![](https://msdnshared.blob.core.windows.net/media/2019/02/App_Password.png)

Step 2 – Install Visual Studio (if needed).
### Part II – Copying / Programming

_**Code Snippet needed**_

Step 1 – Clone the GitHub Repository https://github.com/bledwards1/MailKit_AzureWebApps_Demo

Step 2 – Update the variables inside of the code sample downloaded as shown in the screenshots. The only file you should have to modify is the Default.aspx

Lines to modify: 30, 31, and 32 (optional), 37. Feel free to edit any of the others if you’d like to modify such as 
the subject line, etc.

`              using (var client = new SmtpClient())`
                `{`
                    `message.From.Add(new MailboxAddress("Name", "FromEmail"));`
                    `message.To.Add(new MailboxAddress("Name", "ToEmail"));`
                    `message.Subject = "Google Test Message from web app";`

                    `client.Connect("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);`

                    `// Go to Google Profile to generate an app password rather than using your real password here`
                    `client.Authenticate("FromEmail", "GoogleAppID");`

                    `client.Send(message);`
                    `client.Disconnect(true);`

                    `TextBox1.Text = "Message Sent!";`
                `}`
        

Step 3 – Run the code and check for an email sample!
