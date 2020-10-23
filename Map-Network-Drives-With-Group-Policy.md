# Mapping network drives with group policies
## Created a new GPO
> Opened Group Policy Management in the Server Manager

> Right click on the SYS255 domain  to link the GPO to and selected "Create a GPO in this domain, and Link it here..."

> Named the GPO Mapped drive

##Configure the GPO settings
>  I clicked the GPO and in the Security Filtering I added the Sales-Users group and took away the Authenticated Users. 

> After that I right clicked the GPO and clicked edit. 
>> User configuration -> Preferences -> Windows Settings: then I right clicked the Drive Maps option and created a new mapped drive.

>> In action: I changed it to New to create a new drive

>> Location: I put \\FS01-daniela\Shares\Sales

>> Drive letter: Use -> S

>> Then in the Common tab:
>>> I selected Item-Level Targeting -> New Item -> Selected what OU I wanted to target. Then click Ok.

## gpupdate /force
> After the GPO is configured, on WK02 I ran gpupdate /force to update the policies. 