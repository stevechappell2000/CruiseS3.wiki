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

<b>Sample Request</b>: Below assumes you have already created a connection.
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
        "action": "s3ListBuckets",
        "service": "~UUID",
        "connectionName": "MyAWSConnection",
        "bucketName": "Yourbucket"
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
If you want to insure that a connection is always available, then you can simply add another service to your request;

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
        "action": "s3Connect",
        "service": "~UUID",
        "connectionName": "MyAWSConnection",
        "accessKey": "xxxxxxxxx",
        "secretKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "region": "us-west-2",
        "bucketName": "Yourbucket"
      }
    },
    {
      "parameters": {
        "pluginName": "CruiseS3",
        "action": "s3ListBuckets",
        "service": "~UUID",
        "connectionName": "MyAWSConnection",
        "bucketName": "Yourbucket"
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
In the above, we first perform an s3Connect, then we perform s3ListBuckets action. The result from this request will look something like;
````
{
    "test.s3Connect": {
        "AWSConnection": "true"
    },
    "test.s3ListBuckets": [
        {
            "name": "cruisesamplebucket",
            "owner": {
                "displayName": "stevechappell2000",
                "id": "c97123d5...568bd9ba"
            },
            "creationDate": 1512600629000
        },
        {
            "name": "elasticbeanstalk-us-west-2-327888233030",
            "owner": {
                "displayName": "stevechappell2000",
                "id": "c97123d...8bd9ba"
            },
            "creationDate": 1476640880000
        }
    ]
}
````
In this example we are always passing the s3Connect action. This is a good practice as the plugin will only connect if the "connectionName": "MyAWSConnection" does not already exist in its connect pool. So passing the connect action has little impact on performance and will insure that you always have a valid connection.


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