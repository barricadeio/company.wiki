# Events

## Event 1

### Title
General network scans of your infrastructure

### Details

Network Scan Event

We've noticed an increase in general network scans of your infrastructure coming form Ireland.

The scans are mostly coming form Ireland but we've also noticed they are coming from 3 other countries. Network scans are pretty common.

It seems bening for now, but we're keeping an eye on the progress of the event.

## Event 2

### Title

General Brute-force attempts on SSH

### Details

We've noticed many unsuccessful SSH login attempts using common usernames and passwords originating in the United States. 

The server doesn't seem to be accepting any of these authentication attempts. 

If this changes, we'll let you know.

# Attacks

## Attack 1

### Title

Increase in SQL Injection attempts from a single location

### Details

Ok, no need to panic. We've noticed an IP Address that's been attacking your application directly with SQL Injection attacks. 

Your application (server: domU-13-21-44-12) has been responding correctly with the appropriate error messages. 

You can however block this IP Address and prevent further requests using the command below:

    $> iptables -A INPUT -s 86.45.217.20 -j DROP

If the server responds differently, we'll notify you of an incident right away.

## Attack 2

### Title

Sudden spike in authorization attempts of your Sendmail server

### Details

Your Sendmail server (domU-11-21-24-53) seems to be running a vulnerable version (8.12.9). 

We've noticed a sudden increase in scans and unsuccessful attempts on it. 

You should probably update this software to make sure you are on the safe side.

# Incidents

## Incident 1

### Title

Successful SQL Injection!

### Details

#### Description

We have found an SQL Injection attack that has returned a successful response instead of an empty response like it should have.

This could escalate quickly. We've only seen 1 request with a successful response.

#### We recommend

First, make sure you block the ip address *86.45.217.20* by running this command on server *domU-14-55-124-112*

    $> iptables -A INPUT -s 86.45.217.20 -j DROP
    
The SQL Injection happened on the **/admin/user/add.asp** page, you should consider investigating this as soon as possible. 

Immediately look at all the fields that are taking *user input* on that page. Make sure the input is filtered/sanitized. 


#### Explanation

Running this command will immediately prevent ip **86.45.217.20** from further attacks however the attacker might have a few proxies available. 

We notified you of this attack because of the response body and code seem to be the same as a normal, valid request. 

The web-server returned a **200 Success** message with a body bigger than what an empty error page should return.


## Incident 2

### Title

New vulnerability affecting your MySQL server in the wild!

### Details

#### Description

Uh oh! we've just heard about a MySQL vulnerability affecting some of your servers. It would allow a remote attacker to fully bypass your authentication.

#### We recommend

First, make sure you upgrade to the latest version of MySQL

    $> apt-get upgrade mysql
    
Secondly, we noticed that the MySQL port is visible from within the **Amazon** network, you might want to add a security group to restrict it to your network.


#### Explanation

This command will upgrade your MySQL version to the latest (X.Y.Z) version which is unaffected by the security bug we mentioned.

Just so you know, we keep an eye for vulnerabilities that come out and emerging threats, that's how we found out about this.