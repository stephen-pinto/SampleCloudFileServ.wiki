Welcome to the SampleCloudFileServ wiki!
 
This is just a sample command line file service client. It's currently referring to Azure storage but the concept can be applied to any cloud storage service.

The idea is to develop a file back up service which follows below steps:
1. It will accept root folder from user and then keep a watch over the nested files if they are changed.
2. Once the change happens then it will try to synchronise that with the server.
3. But the idea is that the files will be encrypted when they are moved to the server.
4. So only the changed files are re-encrypted and transferred to the server.