Welcome to the mule-aca wiki!
<!DOCTYPE html>
<html>
<style>
table, th, td {
  border: 1px solid black;
}
div{
	font-size: 70%
}
</style>
<table>
  <col width="20px"/>
  <col width="20px"/>
    <col width="20px"/>
	  <col width="20px"/>
	    <col width="20px"/>
  <tr>
    <th colspan="5">Ambienti</th>
  </tr>
  <tr>
    <td><div></div></td>
    <td><div>LOCAL</div></td>
    <td><div>DEVELOPMENT</div></td>
    <td><div>QUALITY</div></td>
    <td><div>PRODUCTION</div></td>
  </tr>
  <tr>
    <td><div>Stealth Database (Oracle) - ERP</div></td>
    <td><div>host: "stealthdbs.industries.local"<br>port: "1521"<br>user: "MULESOFT_IF"<br>password: "MIF20181213"<br>service_name: "stealthdbs.industries.com"</div></td>
    <td><div>host: "stealthdbs.industries.local"<br>port: "1521"<br>user: "MULESOFT_IF"<br>password: "MIF20181213"<br>service_name: "stealthdbs.industries.com"</div></td>
    <td><div>host: "stealthdbs.industries.local"<br>port: "1521"<br>user: "MULESOFT_IF"<br>password: "MIF20181213"<br>service_name: "stealthdbs.industries.com"</div></td>
    <td><div>host: "stealthdbp.industries.local"<br>port: "1521"<br>user: "mulesoft"<br>password: "0mn1ch@nn€L"<br>service_name: "stealthdbp.industries.com"</div></td>
  </tr>
  <tr>
    <td><div>OMS Database (Oracle) - CX</div></td>
    <td><div>host:         "10.254.101.10"<br>port:         "1521"<br>database:     "pdb_moncler_2"<br>user_name:    "cx_xch"<br>password:     "cx_xch"<br>service_name: "pdb_moncler_2"</div></td>
    <td><div>host:         "pdbtest.mulesoft.local"<br>port:         "1521"<br>database:     "pdb_moncler_2"<br>user_name:    "cx_xch"<br>password:     "cx_xch"<br>service_name: "pdb_moncler_2"</div></td>
    <td><div>host:         "pdbtest.mulesoft.local"<br>port:         "1521"<br>database:     "pdb_moncler"<br>user_name:    "cx_xch"<br>password:     "cx_xch"<br>service_name: "pdb_moncler"</div></td>
    <td><div>host:         "pdb.mulesoft.local"<br>port:         "1521"<br>database:     "pdb_moncler"<br>user_name:    "cx_xch"<br>password:     "cx_xch"<br>service_name: "pdb_moncler"</div></td>
  </tr>
  <tr>
    <td><div>Salesforce Commerce <br>Cloud (SFTP) - SFCC</div></td>
    <td><div>host: "217.58.73.17"<br>port: "2222"<br>username: "webdav_test"<br>password: "Moncler2019$"</div></td>
    <td><div>host: "217.58.73.17"<br>port: "2222"<br>username: "webdav_test"<br>password: "Moncler2019$"</div></td>
    <td><div>host: "217.58.73.17"<br>port: "2222"<br>username: "webdav_test"<br>password: "Moncler2019$"</div></td>
    <td><div><br>host: "212.77.75.120"<br>port: "22"<br>username: "monclerprod"<br>password: "Fpr0dcl3r!ap19"</div></td>
  </tr>
  <tr>
    <td><div>Salsify (SFTP) - PIM </div></td>
    <td><div>host: "ftp.salsify.com"<br>port: "22"<br>username: "moncler"<br>password: "Moncler!Salsify1"<br></div></td>
    <td><div>host: "ftp.salsify.com"<br>port: "22"<br>username: "moncler"<br>password: "Moncler!Salsify1"</div></td>
    <td><div>host: "ftp.salsify.com"<br>port: "22"<br>username: "moncler"<br>password: "Moncler!Salsify1"</div></td>
    <td><div>host: "ftp.salsify.com"<br>port: "22"<br>username: "moncler"<br>password: "Moncler!Salsify1"</div></td>
  </tr>
  <tr>
    <td><div>Stealth Database (MS Server) - ERP - Proelia</div></td>
    <td><div>host: "100.1.7.197"<br>port: "1433"<br>username: "userbridge"<br>password: "bridgeuser"<br>database: "ProeliaWebLabel"</div></td>
    <td><div>host: "srvpdsql.mulesoft.local"<br>port: "1433"<br>username: "userbridge"<br>password: "bridgeuser"<br>database: "ProeliaWebLabel"</div></td>
    <td><div>host: "srvpdsql.mulesoft.local"<br>port: "1433"<br>username: "userbridge"<br>password: "bridgeuser"<br>database: "ProeliaWebLabel"</div></td>
    <td><div>proelia_erp:<br>host: "srvpdsql.mulesoft.local"<br>port: "1433"<br>username: "userbridge"<br>password: "bridgeuser"<br>database: "ProeliaWebLabel"</div></td>
  </tr>
  <tr>
    <td><div>Warda API - DAM (PRD_017)</div></td>
    <td><div>http: <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type: <br>"client_credentials"<br>client_id: <br>"3cgqUCzgL8q94tLrZYJkT0owQarsDQj5"<br>client_secret: <br>"LdPQg4VgL3940fSZHu2aWfRPC3MTg7vXpeutV4CT1tnXrgjCLaTI02jQg5KVghtz"<br>audience: <br>"auth0-integration-api"<br>warda_post: <br>"https://api-test.wardacloud.com/pdmf/v1/product/feed"<br></div></td>
    <td><div>http: <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type: <br>"client_credentials"<br>client_id: <br>"3cgqUCzgL8q94tLrZYJkT0owQarsDQj5"<br>client_secret: <br>"LdPQg4VgL3940fSZHu2aWfRPC3MTg7vXpeutV4CT1tnXrgjCLaTI02jQg5KVghtz"<br>audience: <br>"auth0-integration-api"<br>warda_post: <br>"https://api-test.wardacloud.com/pdmf/product/feed"</div></td>
    <td><div>http: <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type: <br>"client_credentials"<br>client_id: <br>"3cgqUCzgL8q94tLrZYJkT0owQarsDQj5"<br>client_secret: <br>"LdPQg4VgL3940fSZHu2aWfRPC3MTg7vXpeutV4CT1tnXrgjCLaTI02jQg5KVghtz"<br>audience: <br>"auth0-integration-api"<br>warda_post: <br>"https://api-test.wardacloud.com/pdmf/product/feed"</div></td>
    <td><div>http: <br>"https://warda-prod.eu.auth0.com/oauth/token"<br>grant_type: <br>"client_credentials"<br>client_id: <br>"Qng7AOUBaI27IbLDfAog9028WJBD1z7z"<br>client_secret: <br>"SXufxyW1yQaKPE8AISSGO0i6R0M0tGQB5yucat3PRWVP8bcT2pHUWXTf6aCM-7Zg"<br>audience: "auth0-integration-api-v2"<br>warda_post: <br>"https://api.wardacloud.com/pdmf/product/feed"</div></td>
  </tr>
  <tr>
    <td><div>DAM - PIM (PRD_010)</div></td>
    <td><div>http:                  <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type:<br>"client_credentials"<br>client_id:<br>"g6I99olrYfTDjpFw0JZ9njL2DqrgwKk5"<br>client_secret:<br>"8wH8dMJR79PS7LArJkf6561AIO2w3GZPPVX28Yw03Vz2ehnT5r8DS2t6yZ1oB1bb"<br> audience: <br>"auth0-integration-api-v2"<br>host_asset_warda:      <br>"https://api-test.wardacloud.com/cdmf/publishable"<br>host_published_warda:  <br>"https://api-test.wardacloud.com/cdmf/published"<br>salsify:<br>host_post:        <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/digital_assets"<br>access_bearer:     <br>"Bearer 64c1fc7c36d4279c2807f0100750328e7298a04fe21592001a2b7ba154da6463"<br>confirm_host_post: <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/products"</div></td>
    <td><div>http:                  <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type:<br>"client_credentials"<br>client_id:<br>"g6I99olrYfTDjpFw0JZ9njL2DqrgwKk5"<br>client_secret:<br>"8wH8dMJR79PS7LArJkf6561AIO2w3GZPPVX28Yw03Vz2ehnT5r8DS2t6yZ1oB1bb"<br> audience: <br>"auth0-integration-api-v2"<br>host_asset_warda:      <br>"https://api-test.wardacloud.com/cdmf/publishable"<br>host_published_warda:  <br>"https://api-test.wardacloud.com/cdmf/published"<br>salsify:<br>host_post:        <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/digital_assets"<br>access_bearer:     <br>"Bearer 64c1fc7c36d4279c2807f0100750328e7298a04fe21592001a2b7ba154da6463"<br>confirm_host_post: <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/products"</div></td>
    <td><div>http:                  <br>"https://warda-test.eu.auth0.com/oauth/token"<br>grant_type:<br>"client_credentials"<br>client_id:<br>"g6I99olrYfTDjpFw0JZ9njL2DqrgwKk5"<br>client_secret:<br>"8wH8dMJR79PS7LArJkf6561AIO2w3GZPPVX28Yw03Vz2ehnT5r8DS2t6yZ1oB1bb"<br> audience: <br>"auth0-integration-api-v2"<br>host_asset_warda:      <br>"https://api-test.wardacloud.com/cdmf/publishable"<br>host_published_warda:  <br>"https://api-test.wardacloud.com/cdmf/published"<br>salsify:<br>host_post:        <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/digital_assets"<br>access_bearer:     <br>"Bearer 64c1fc7c36d4279c2807f0100750328e7298a04fe21592001a2b7ba154da6463"<br>confirm_host_post: <br>"https://app.salsify.com/api/v1/orgs/s-11138ec7-740b-455c-8304-fe5a2eda2722/products"</div></td>
    <td><div>http:                  <br>"https://warda-prod.eu.auth0.com/oauth/token"<br>grant_type:           <br>"client_credentials"<br>client_id:<br>"GtzIEln7cUl0SDpi8xMR23PYFVTPXG8q"<br>client_secret:<br>"_191BBBd5G2qrS1FW0TOe5_W9AuHudIJ5Yr6tm2KYbYlxM0kUGG5U6lsrf0haegJ"<br>audience:<br>"auth0-integration-api-v2"<br>host_asset_warda:<br>"https://api.wardacloud.com/cdmf/publishable"<br>host_published_warda:<br>"https://api.wardacloud.com/cdmf/published" <br>salsify:<br>host_post:<br>"https://app.salsify.com/api/v1/orgs/s-67652c5b-5cfe-4a36-a5a0-800db97ae49b/digital_assets"<br>access_bearer:<br>"Bearer 64c1fc7c36d4279c2807f0100750328e7298a04fe21592001a2b7ba154da6463"  <br>confirm_host_post:<br>"https://app.salsify.com/api/v1/orgs/s-67652c5b-5cfe-4a36-a5a0-800db97ae49b/products"</div></td>
  </tr>
  <tr>
    <td><div>Dynamics Database (MS SERVER) - CRM</div></td>
    <td><div>server: "100.1.7.34\\SQLSERVERCRM2016"<br>port: "1433"<br>user: "mulesoftuser"<br>password: "k@S8NYTC7Jmp25"<br>database: "INTEGRATION"</div></td>
    <td><div>server: "crmdyndbtst.mulesoft.local\\SQLSERVERCRM2016"<br>port: "1433"<br>user: "mulesoftuser"<br>password: "k@S8NYTC7Jmp25"<br>database: "INTEGRATION"</div></td>
    <td><div>server: "crmdyndbtst.mulesoft.local\\SQLSERVERCRM2016"<br>port: "1433"<br>user: "mulesoftuser"<br>password: "k@S8NYTC7Jmp25"<br>database: "INTEGRATION"</div></td>
    <td><div>server: "crmdyn365.mulesoft.local"<br>port: "1433"<br>user: "mulesoftuser"<br>password: "k@S8NYTC7Jmp25"<br>database: "INTEGRATION"</div></td>
  </tr>
  <tr>
    <td><div>Dynamics API SOAP SERVICE - CRM</div></td>
    <td><div>url: "https://testcrmdyn.industries-group.com/XRMServices/2011/Organization.svc"<br>user: "pep_domain\\sfmcintegration"<br>password: "Nd1xrYmcqIHKgtFfa68e"</div></td>
    <td><div>url: "https://testcrmdyn.industries-group.com/XRMServices/2011/Organization.svc"<br>user: "pep_domain\\sfmcintegration"<br>password: "Nd1xrYmcqIHKgtFfa68e"</div></td>
    <td><div>url: "https://testcrmdyn.industries-group.com/XRMServices/2011/Organization.svc"<br>user: "pep_domain\\sfmcintegration"<br>password: "Nd1xrYmcqIHKgtFfa68e"</div></td>
    <td><div>url: "https://crmdyn.industries-group.com/XRMServices/2011/Organization.svc"<br>user: "pep_domain\\sfmcintegration"<br>password: "Nd1xrYmcqIHKgtFfa68e"</div></td>
  </tr>
  <tr>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
  </tr>
  <tr>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
  </tr>
  <tr>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
  </tr>
  <tr>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
    <td><div></div></td>
  </tr>
</table>
</html>