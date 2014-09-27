## OVERVIEW

concrete5 Stack greatly simplifies the development and management of concrete5 hosting. Many content management systems are focused on developer or site owner needs, but concrete5 is a CMS that truly delivers the best to both worlds. An in-context editing toolbar makes it easy to make changes as you navigate the live website. A truly MVC architecture and API make it easy for developers to truly use the CMS as building blocks.

## Easy to Install

concrete5 Stacks are built with one goal in mind: to make it as easy as possible to install open source software. Our installers completely automate the process of installing and configuring all of the software included in each Stack, so you can have everything up and running in just a few clicks.

## COMPONENTS

* Ubuntu 12.04
* PHP 5.3.10
* MySQL 5.5
* Apache 2.2.22
* Concrete5 5.6.2.1

## DEFAULT USERNAMES AND PASSWORDS

### SSH

```
ssh -i /path/to/my-key-pair.pem ubuntu@${public_hostname}
```

### Database

* MySQL root: your instance ID

### concrete5

* User: admin
* Password: your instance ID

## Support

info+concrete5@digitalcube.jp

## Documentation

http://www.concrete5.org/documentation/

## 9. A fix for CVE-2014-6271
you will need to run the command:
```
sudo apt-get update
```
you may need to run the following command:
```
sudo apt-get upgrade bash
```