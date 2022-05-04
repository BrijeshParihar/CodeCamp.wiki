# install the "next" release of Zowe CLI
npm install -g @zowe/cli@next

zowe plugins install @zowe/cics-for-zowe-cli@zowe-v2-lts @zowe/db2-for-zowe-cli@zowe-v2-lts @zowe/ims-for-zowe-cli@zowe-v2-lts @zowe/mq-for-zowe-cli@zowe-v2-lts @zowe/zos-ftp-for-zowe-cli@zowe-v2-lts


zowe plugins install @zowe/db2-for-zowe-cli@zowe-v2-lts


# Creating a user profile
Before you start using the IBM Db2 plug-in, create a profile with details of the Db2 system you're connecting to.

The Db2 server host name
The Db2 server port number
The database name (you can also use the location)
To get the Db2 system information, the following two methods can be used.

Issue the command -DISPLAY DDF in the Db2 SPUFI command on z/OS
or

View the JES spool for the MSTR job for the Db2 subsystem and search for the message DSNL004I. For example, for the database DI2E the JES job DI2EMSTR will have an entry with similar to:
DSNL004I  #DI2E DDF START COMPLETE  025        
           LOCATION  DSNV102E                  
           LU        GBIBMIYA.IYCYZDBE         
           GENERICLU -NONE                     
           DOMAIN    host.ip.address.com  
           TCPPORT   40100                     
           SECPORT   30100
The DOMAIN is used for the <hostname>, the TCPPORT for the <port> and the LOCATION for the <database> in the zowe create profile command.

In addition to the host, port and database you'll need

The user name
The password
If your Db2 systems use a secure connection, you can also provide an SSL/TSL certificate file.

# To create a db2 team profile in Zowe CLI, open the zowe.config.json file and specify the properties for the port and database:

for first time.
Create team profile configuration files run following command.
zowe config init

The zowe config init command ensures that your credentials are stored securely on your computer by default.


"db2": {
  "type": "db2",
  "properties": {
    "port": 0,
    "database": ""
  },
  "secure": []
}