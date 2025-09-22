## NGINX LOG PARSE SCRIPT

This python script is used to parse nginx log files. 
The script accepts a user-provided URL as a command-line (CLI) argument, which it then uses to retrieve, extract, and parse the associated log files.
It analyzes the logs and return the following metrics:
1. Status codes
2. Total amount of data transfered in GB
3. Number of requests to each unique path

**NB:**
1. The user must install pandas
2. The nginx log should have the format as shown the [link](https://raw.githubusercontent.com/elastic/examples/refs/heads/master/Common%20Data%20Formats/nginx_json_logs/nginx_json_logs)



## How to use script
Run the script as a python code on the command line parsing the URL as a command line argument in quotes (" ").  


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
