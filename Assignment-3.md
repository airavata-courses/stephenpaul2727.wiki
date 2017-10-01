## Assignment 3

### JIRA ISSUE: 
https://issues.apache.org/jira/browse/AIRAVATA-2520

### ISSUE DESCRIPTION:
In experiment edit mode (when editing and in cloned experiments) the maximum number of nodes, CPUs, and wall-time limits are not validated. Validation is failing for the above-mentioned attributes.

### PULL REQUEST:
https://github.com/apache/airavata-php-gateway/pull/69

### FIX:
JQuery seems to be disabled for the experiment edit page. As the code validating those fields is populated by JQuery, It has to be enabled on that page. When JQuery is included, the page seems to be overwriting the fields with default values. Instead, I had to store the previously given values in a hidden field and overwrite the fields again using JQuery on page Load. 

