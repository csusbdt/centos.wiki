## Overview

This page explains one way to set up a Subversion repository on a CentOS server. This page assumes that you have set up the server using [CentOS Server Base Install](wiki/Base).

## Install Required Packages

Run the following yum command to install various packages.

    yum install httpd mod_ssl mod_dav_svn

## Create Repository

Create the repository and make apache the owner so that it has sufficient write privileges.

    cd /home/turner
    mkdir repo
    svnadmin create repo
    chown -R apache:apache repo

## Configure Web Server

Make sure apache starts when system boots.

    chkconfig httpd on

All web transactions will be through port 443 over https. Run the following program to open the https port:

    system-config-securitylevel-tui

The following sub-sections explain how to set up access permissions to the repository in different ways. In all these cases, you need to have apache process the configuration directives when it initializes. One way to do this is to create file /etc/httpd/conf.d/repos.conf and place the relevant configuration into it.

## Read and Write to Valid Users

To enable svn access to user maintained repositories, add the following lines to repos.conf.

```
<Location /turner>
    DAV svn
    SVNPath /home/turner/repo
    AuthType Basic
    AuthName "Subversion repository"
    AuthUserFile /home/turner/svn-users
    Require valid-user
</Location>
```

Create svn-users with user turner with the following command.

    htpasswd -c /home/turner/svn-users turner

To add additional users, omit -c.

    htpasswd -c /home/turner/svn-users smith

## Read and Write to Group

Use the following directives to restrict access to the repository by group.

```
<location /turner>
      DAV svn
      SVNPath /home/turner/repo
      AuthType Basic
      AuthName "repository"
      AuthUserFile /home/turner/svn-users
      AuthGroupFile /home/turner/svn-groups
      Require group repo
</location>
```

Create file svn-groups with the following content, assuming that turner and smith are in the svn-users file.

    repo: turner smith

See the previous section to see how to create svn-users.

## Read to All, Write to Group

Use the following configuration to restrict write access to the repository by group, but allow read access to everyone.

```
 <location /turner>
    DAV svn
    SVNPath /home/turner/repo
    AuthType Basic
    AuthName "repository"
    AuthUserFile /home/turner/svn-users
    AuthGroupFile /home/turner/svn-groups
    <LimitExcept GET PROPFIND OPTIONS REPORT>
        Require group repo
    </LimitExcept>
 </location>
```

See previous sections to see how to create svn-users and svn-groups.

## Read to Read Group, Write to Write Group

Use the following configuration to provide read access to users in the group repo-read and read/write access to the group repo-write.

```
 <location /turner>
    DAV svn
    SVNPath /home/turner/repo
    AuthType Basic
    AuthName "repository"
    AuthUserFile /home/turner/svn-users
    AuthGroupFile /home/turner/svn-groups
    <Limit GET PROPFIND OPTIONS REPORT>
        Require group repo-read
    </Limit>
    Require group repo-write
 </location>
```

See previous sections to see how to create svn-users and svn-groups. In svn-groups, declare and use the two groups repo-read and repo-write.

## Start Apache

    service httpd start
