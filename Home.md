The CuiseS3 plugin provides access to AWS S3 buckets. The Core Service Engine (CSE) acts as the plugins orchestration engine and you can learn more about it [here.](https://github.com/stevechappell2000/cruise/wiki/Cruise-Service-Engine) This document is only going to focus on this specific plugin.

<b>CruiseS3</b> plugin is generally the most important plugin as you can use the plugin to store and access service JSON for execution. As described in the CSE docs, the CSE processes JSON requests. These requests are executed against the plugins to perform some action and generate a response.

The CruiseS3 plugin supports the following actions;
<ul>
<li><font color="blue">info</font> - <i>getPlugin Information</i>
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
