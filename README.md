## NGINX LOG PARSE SCRIPT

This python script is used to parse nginx log files. 
It uses provided URL passed on the cli as argument to extract and parse the log files.
It analyses the logs and return the following:
1. Status codes
2. Data in GB
3. Unique path

**NB:**
1. The user must install pandas
2. The nginx log should have the format as shown the link below



## How to use script
Run the script as a python code on the command line parsing the URL as a command line argument in " ".  


## Answers to the challenge:

Q.1 Status codes 
* Total number of success codes: **17544**
* Total number of client error status codes: **33918**
* Total number of server error status codes: **0**

Q.2 Total amount of data transferred: **31.61 GB**

Q.3 Unique paths 
* Number of requests to unique path (product_1): **30285**
* Number of requests to unique path (product_2): **21104**
* Number of requests to unique path (product_3): **73**


#### Link to the nginx file used
Nginx log file used: [nginx_logs](https://raw.githubusercontent.com/elastic/examples/refs/heads/master/Common%20Data%20Formats/nginx_json_logs/nginx_json_logs)
