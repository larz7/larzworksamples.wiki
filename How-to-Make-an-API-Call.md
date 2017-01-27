##Using Postman
=========================

[Postman](https://www.getpostman.com) is the primary tool used within Engineering to test APIs.  Perform the following steps to get started using Postman.

  1. Device certs. Import the certificates into your keychain using the `.p12` file. If you need to re-create the `.p12` file, use the following command: `openssl pkcs12 -export -out certificate.p12 -inkey 0000183D_Cert2_key.pem -in 0000183D_Cert2.pem`, then run `open certificate.p12` and the KeyChain Utility will start the import process
  2. Import the `postman.json` collection into Postman
  3. Create an environment (say `dev` or `qa` or `local`)
  4. Define `test1Url` as TestService's one-way SSL url (ends with port 9444)
  5. Define `TestServiceAuthUrl` as TestService's two-way SSL url (ends with port 9443)
  6. Define `deviceId` and enter the deviceId matching your certificate
  7. Use the Authorize API in the Auth folder to authenticate. Make sure to select your device certificate when Chrome prompts.
  	 Note 1: In the most recent Postman app (3.2.16 or maybe later), the cert may not be prompted. Use the browser to navigate to `TestServiceoUrl` (port 9443) and select the device cert. Also turn ON the Postman proxy interceptor.
  	 Note 2: If you are testing locally, use the `Local` header Preset. For `Local` header preset, add key-values `im-cname` as `{{deviceId}}` and `X-SSL-ISSUER` as `test`. 
  8. Use the Bootup API in the Auth folder to complete the startup process.
  9. Make API calls. 
    
