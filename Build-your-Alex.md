# Running the web server on Raspberry Pi
1. Download Apache web server: `sudo apt-get install apache2`
2. Download PHP server: `sudo apt-get install libapache2-mod-php5`
3. Download subversion: `sudo apt-get install subversion`
4. Navigate to web server root: `cd /var/www`
5. Get the web site: `sudo svn checkout https://github.com/culturelab/csc8604-alex/trunk/web alex`
6. Navigate to the web site root: `cd alex`
7. Create the folder for content: `sudo mkdir contents`
8. Allow the web site to access store the content: `sudo chmod 777 contents`
9. Test in web browser! `http://alex-pi/alex`

