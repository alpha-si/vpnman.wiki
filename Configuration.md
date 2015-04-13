# Configuration

In the configuration page of VPNMAN frontend you can set:

## Certificate Authority
VPNMAN requires a CA to create VPN certificates. If you already had a CA keys pair you can set it using the following configuration parameters:

<table>
<tr><td>CA_CRT_FILE</td><td>Path of CA certificate file (.crt)</td></tr>
<tr><td>CA_KEY_FILE</td><td>Path of CA private key file (.key)</td></tr>
<tr><td>CA_PASSPHRASE</td><td>Optional password for the private key</td></tr>
</table>

If you don't have a CA keys pair you can create it using the **BUILD CA** button. Note that before create a new CA you must set all the certificate parameters (see following paragraph).

## Certificate Parameters
All the VPNMAN created certificates are set using these parameters: 
<table>
<tr><td>SERVER_COUNTRY_CODE</td><td>Certificate country code</td></tr>
<tr><td>SERVER_EMAIL</td><td>Certificate reference mail</td></tr>
<tr><td>SERVER_LOCALITY</td><td>Certificate locality</td></tr>
<tr><td>SERVER_ORG_NAME</td><td>Certificate organization name</td></tr>
<tr><td>SERVER_ORG_UNIT</td><td>Certificate organization unit</td></tr>
<tr><td>SERVER_ORG_UNIT</td><td>Certificate state or province</td></tr>
</table>
__WARNING:__ all the values must be set, do not leave the fields blank!

## VPNMAN Parameters
<table>
<tr><td>SERVER_ADDR</td><td>OpenVPN Server public IP or HOSTNAME</td></tr>
<tr><td>VPN_ROOT_PATH</td><td>Absolute path of your  VPNMAN <b>/vpn/</b> sub-folder (including the trailer slash)</td></tr>
</table>

## Check Configuration
In the __Check Configuration__ tab you can run some configuration checks:

* Required PHP Modules;
* Database connection;
* CA keys;
* Permission for VPN start/stop script execution;
* __VPN_ROOT_PATH__ write permission;
* __allow_vpn__ firewall chain;
