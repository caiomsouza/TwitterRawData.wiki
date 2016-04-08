Welcome to the TwitterRawData wiki!

SCP Tutorial

First thing you have to send the .pem file to the server using the command line below:
scp -i "twitter-collectors.pem" /Users/caiomsouza/Desktop/myfiles/twitter-collectors.pem ubuntu@54.165.247.216:/home/ubuntu/

How to connect in a Server:
ssh -i "twitter-collectors.pem" ubuntu@54.165.247.216

Get files from one server and copying to another
scp -i "twitter-collectors.pem" -r ubuntu@52.201.243.197:/home/ubuntu/twitters /home/ubuntu/twitters/twitter-collector01/

scp -i "twitter-collectors.pem" -r ubuntu@52.201.214.141:/home/ubuntu/twitter-collector02 /home/ubuntu/twitters/twitter-collector02/

scp -r catbert@192.168.1.103:/home/catbert/evil_plans/ .


