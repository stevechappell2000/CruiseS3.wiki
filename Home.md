The CuiseS3 plugin provides access to AWS S3 buckets. The Core Service Engine (CSE) acts as the plugins orchestration engine and you can learn more about it [here.](https://github.com/stevechappell2000/cruise/wiki/Cruise-Service-Engine) This document is only going to focus on this specific plugin.

<b>CruiseS3</b> plugin is generally the most important plugin as you can use the plugin to store and access service JSON for execution. As described in the CSE docs, the CSE processes JSON requests. These requests are executed against the plugins to perform some action and generate a response.

The CruiseS3 plugin supports the following actions;
<ul>
<li><font color="blue">PlugInInfo</font> - <i>get information about the pluging</i>
<li><font color="blue">echo</font> - <i>Echos the request back as response.</i>
<li><font color="blue">attachService</font> - <i>Gets a String object from an S3 Bucket.</i>
<li>s3ListBuckets - <i>Lists all the S3Buckets for the current connection</i>
<li>s3ListAllFiles - <i>Lists all the files in the current bucket</i>
 <li>s3ListPrefixFiles - <i>Lists all the files in the current bucket</i>
<li>s3PutString - <i>Puts an String object into an S3 Bucket.</i>
 <li>s3GetString - <i>Gets a String object from an S3 Bucket.</i>
<li>s3Put - <i>Puts an object into an S3 Bucket.</i>
<li>s3Get - <i>Gets an object into an S3 Bucket.</i>
</ul>

The first three actions are "Standard Plugin" functions. While a plugin is not required to support them, it is highly recommended. The remainder of the actions (all prefixed with s3) are considered plugin specific and are generally the commands that are used by the application developers to perform some action.

The <b>attachService</b> action is special. It is used to import, or to inject additional services into the request. The injected service(s) must reside in S3, as this is the plugin being asked to perform the attach, other plugins also support this action - such as CruiseDBPlugin (so you can attach services stored in a database), etc.

````
{
  "parameters": {
    "name": "CruiseDirector",
    "id": "Generated"
  },
  "services": [
    {
      "parameters": {
        "pluginName": "CruiseS3",
        "action": "attachService",
        "attach": "ServiceNameToAttach",
        "deleteService.CUSTOMERINDEX": "0000000000001002",
        "service": "thisService",
        "connectionName": "CruiseS3",
        "bucketName": "cruisesamplebucket"
      }
    }
  ],
  "credentials": {
    "parameters": {
      "username": "admin",
      "password": "admin"
    }
  }
}
````
the above is a sample S3 request with an attach action. Since the "services" object is an array of services, the attach action will retrieve the named S3 Object, parse out all the services and append them to the "services" array directly after the attach action service.