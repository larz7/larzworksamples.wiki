# Current Deployments
===========================

`qa-a-aws.xxx.xxx.xx`

  * Services: `test3:qa@approved`

`qa-b-aws.xxx.xxx.xx`
  
  * Services: `test3:qa@approved`

`qa-c-aws.xxx.xxx.xx`

  * Services: `test3:qa@validated`

`qa-d-aws.xxx.xxx.xx`

  * Services: `test3:qa@validated`

`qa-e-aws.xxx.xxx.xx`

  * Services: Either `@validated` or `@approved`
  * *NOTE*: `qa-e`is volatile.

Use of multi-module project
===========================

There are currently 4 modules:

   * `root` top-level module used for aggregation, module folder is "."
   * `http` containing Play app (targeting the hummingbird device), module folder is "http"
   * `core` containing the libraries supporting the web service, module folder is "core"
   * `testsuite` containing Gatling based integration/perf tests, module folder is "testsuite"


Generic operations such as compile or test can be run in the same way from the top level folder (i.e. `sbt compile`).
As of now commands are not propagated to `testssuite` module by default. To compile it you need to switch to it explicitly
like in the following example:

    sbt "project testsuite" compile


Using Postman
=========================

Use the [postman collection](docs/postman.json) to test APIs. You will need:

  1. Device certs. Import the certificates into your keychain using the `.p12` file. If you need to re-create the `.p12` file, use the following command: `openssl pkcs12 -export -out certificate.p12 -inkey 0000183D_Cert2_key.pem -in 0000183D_Cert2.pem`, then simply run `open certificate.p12` and the KeyChain Utility will start the import process
  2. Import the `postman.json` collection into Postman
  3. Create an environment (say `dev` or `qa` or `local`)
  4. Define `test1Url` as TestService's one-way SSL url (ends with port 9444)
  5. Define `TestServiceAuthUrl` as TestService's two-way SSL url (ends with port 9443)
  6. Define `deviceId` and enter the deviceId matching your certificate
  7. Use the Authorize API in the Auth folder to authenticate. Make sure to select your device certificate when Chrome prompts.
  	 Note 1: In the newer Postman app (3.2.16 or maybe later), the cert may not be prompted. Use the browser to browse the `TestServiceoUrl` (port 9443) and select the device cert. Also turn ON the Postman proxy interceptor.
  	 Note 2: If you are testing locally, use the `Local` header Preset. For `Local` header preset, add key-values `im-cname` as `{{deviceId}}` and `X-SSL-ISSUER` as `test`. 
  8. Use the Bootup API in the Auth folder to complete the startup process.
  9. Make API calls. 
    
IDE integration
=========================

Add module plugins to ~/.sbt/plugins. See [global plugins] (http://www.scala-sbt.org/release/docs/Getting-Started/Using-Plugins )
for additional details. 

ScalaFmt
=========================

This project uses Scalafmt.  Scalafmt is a tool that:
* Checks your source files to see if they conform to a set of style rules
* Reformats your source files to force them into compliance with a set of style rules

If you attempt to merge files that violate these rules, your Travis build will fail with an error that looks like this:

`Exception in thread "main" org.scalafmt.Error$MisformattedFile: /home/travis/build/xxxx/xxxxx/./core/src/main/scala/intelmedia/ws/sdk/lib/drm/DrmManager.scala is mis-formatted`

The style rules are in this file: [.scalafmt.conf](.scalafmt.conf)

There is an optional Intellij plugin.  You can use it to reformat files from within the IDE.  Installation instructions
can be found [here](https://olafurpg.github.io/scalafmt/#Installation)

To check the format you can use the following alias command:

`sbt checkFormat`

This project has the scalafmt sbt plugin.  You can **reformat all of your code** with a **sbt single command**:

`sbt format`


