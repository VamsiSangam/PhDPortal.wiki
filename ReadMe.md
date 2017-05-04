# Readme for Installation of Libraries and Setup Files.

All the libraries used for the development of the project are listed in the **requirements.txt** file

They are:
1. django==1.9
2. reportlab
3. selenium
4. python-dateutil
5. pytz
6. tzlocal
7. celery==3.1.18
8. redis==2.10.3
9. cryptography
10. pyenchant

**How to Install?**
* Since we worked on visual studio 2015, we just need to install the **requirements.txt** file,in order to get all these libraries installed in the virtual environment created.

* Or, one can install these through **command line** using commands.
* For example **pip install django**  --> By doing this the latest version of the django gets installed.

* But if you want to install the specified version the command line looks like  **pip install django==1.9**
* Then the django, 1.9 version gets installed in our environment.

**Specified versions used**
* Python >= 3.4
* Django == 1.9
* tzlocal == 1.4 (latest version).
* redis == 2.10.3
* pytz == 2016.10 (latest version).
* celery == 3.1.18
* pyenchant == 1.6.8 (latest version).
* cryptography >= 1.8.1
* Selenium (latest version) --> Optional, we used this for testing purposes.
* Report lab --> Not required, used latex instead of this.