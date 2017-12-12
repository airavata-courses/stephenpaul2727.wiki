# **Final Report**  
  
![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png)
 
## List of all my contributions to Apache Airavata Gateway Portals through Fall '17

This final report addresses all the issues/features that I have worked on throughout Fall 2017 as a part of Science Gateway Architecture Course. This Wiki will also touch the surface of each issue about aspects like Problem Statement, Solution Method, Evaluations, Recommendations, and list of contributions to each issue in particular.

## Git Commits  
Please find my commit history [here](https://github.com/apache/airavata/commits/develop?author=sachinkariyattin)

## Assignment 3

### Problem Statement  
> **AIRAVATA-PHP-GATEWAY-PORTAL** 

**JIRA Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2520

**Issue Type:** Bug Fix

In experiment edit mode (when editing and in cloned experiments) the maximum number of nodes, CPUs and wall-time limits are not validated.

Currently, In edit mode, the user can enter values greater than the maximum limit for node, CPU and wall time and save. In edit mode, these should be validated and user restricted to enter above the maximum defined at SciGaP level.

### Solution Method 
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/69 (**_Merged_**)

The codebase is complex and I have to delve deep into code snippets in various areas to know the issue. But the issue seems to be rather simple. JQuery seems to be disabled for the experiment edit page. As the code validating those fields is populated by JQuery, It has to be enabled on that page. When JQuery is included, the page seems to be overwriting the fields with default values. Instead, I had to store the previously given values in a hidden field and overwrite the fields again using JQuery on page Load.

[[https://github.com/airavata-courses/stephenpaul2727/blob/master/Assignment1/images/assignment3.png]]

### Evaluation and Recommendations
Jquery is disabled for a particular code chunk which seemed to cause this problem of validation. As JQuery is used for validation, Absence of JQuery scripts made the validation fail. I added the script files which resulted in another issue. It seems the values are being set to default instead of the previous values set in create phase. I included a script for jquery to update values of CPU Count, Node Count, Wall Time and Physical Memory to previously set values on page load. This fix has been merged with **Master Branch** of Apache Airavata PHP Gateway.

### Related Wiki  
https://github.com/airavata-courses/stephenpaul2727/wiki/Assignment-3 

## Assignment 4

### Problem Statement  
> **AIRAVATA-PHP-GATEWAY-PORTAL**  

**JIRA Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2444 

**Issue Type:** Improvement

In Users Listing Page, Each user should have their first name, last name, and email listed as well. Currently, only the username is listed. The listing above makes search and locating user accounts easy.

### Solution Method   
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/73 (**_Merged_**)

[[https://github.com/airavata-courses/stephenpaul2727/blob/master/Assignment1/images/assignment4.png]]

As the Airavata API has endpoints which will provide each user's information in detail like first name, last name and email, I Leveraged it on the back-end, modified keycloak and passed them on to front-end to successfully display the table listing with additional fields.
As there is an additional roles filter, I also need to change the code in another place 'IamAdminServiceUtilities' to also return user's information like first name, last name, email to front-end. This improvement has been made and is merged with ** Develop Branch **.

### Evaluation and Recommendations
Tested locally and on dev.testdrive. The new implementations work without any hassles.

### Related Wiki  
https://github.com/airavata-courses/stephenpaul2727/wiki/Assignment-4  

## Assignment 5

### Problem Statement  
> ** AIRAVATA-PHP-GATEWAY-PORTAL **

**Issue Type:** Improvement

**JIRA Issue 1:** https://issues.apache.org/jira/browse/AIRAVATA-2279

Gateway credential store UI also to have the same format as individual user settings. 
Currently, there is no description or a copy button to copy the public key in gateway credential store.
Unifying the UI with User settings will make it easy for the gateway admins. Same applies for the Password credentials. Also displaying the token to the UI user is not useful.

**JIRA Issue 2:** https://issues.apache.org/jira/browse/AIRAVATA-2280 

When assigning a credential store token to resources, show the description in drop down. Currently, in Gateway management, we display the token when it comes to assigning the public keys. Instead, show the description so it is more identifiable and meaningful.

Both the above-mentioned issues go hand-in-hand with each other. 2nd Issue is dependent on each issue having a description attribute associated with it.

### Solution Method  
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/77  (**_Merged_**)

[[https://github.com/airavata-courses/stephenpaul2727/blob/master/Assignment1/images/assignment51.png]]

** ISSUE 2279 **
This is an improvement to the existing Credential Store Implementation in Airavata PHP Gateway inside Admin Dashboard Module. Currently, each credential doesn't have an admin defined description. Instead, it has a token value which doesn't detail much about each key. 

I changed the User Interface to make the admin have the ability to provide a description for each SSH token as well as password credential (which should be unique). I also added the ability for admin to copy the ssh token field as it is prevented to be selected by default. I also added back-end code in various places to support the front-end operations. Also, Successfully integrated with Airavata API.

[[https://github.com/airavata-courses/stephenpaul2727/blob/master/Assignment1/images/assignment52.png]]

** ISSUE 2280 **

Currently, the Gateway Management UI only lists the inane token values in the drop-down for each ssh token. If an end user wanted to set his preferences for a compute resource, he has to provide a resource specific credential store token which he can select from a drop-down of credential tokens that he has. It lists a bunch of token values which doesn't make any sense in particular. 

Following the implementation of 2279, I was also able to link the description field code added in 2279 to 2280. I had written code to send that description field and token value map to the front-end. Now the drop-down in compute resource will list a description which is provided by end user himself instead of some auto-generated token value. 

### Evaluations and Recommendations: 

I had tested it locally and on dev.testdrive. This is working as expected. 

### Related Wiki
https://github.com/airavata-courses/stephenpaul2727/wiki/Assignment-5

## Assignment 6

### Problem Statement  
> **AIRAVATA-DJANGO-PORTAL**

**Issue Type:** Improvement

**JIRA Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2610

Currently, the group's user interface is just using bootstrap components and is not leveraging the Vue JS front-end framework to display UI. The Django Framework also doesn't have a tight integration with Airavata API endpoints. No pagination for the groups.

** TODO **:
Redesign the Groups User Interface to write new Vue JS Components for displaying the groups UI.
Add UI for performing CRUD operations on the groups UI.
Add Pagination to the back-end Django modules for groups as well as write models for groups in the frontend.
Integrate the backend groups with Airavata API Endpoints.

[[https://github.com/airavata-courses/stephenpaul2727/blob/master/Assignment1/images/assignment6.png]]

### Solution Method  
**Pull Request:**   https://github.com/apache/airavata-django-portal/pull/4

Initial Learning curve of getting a good understanding of the current code in Airavata Django Portal. Learning Airavata Django and Vue JS. Added a new Vue project for the group's app inside Airavata Django Portal. Added new components for managing groups which are of two types. Groups that user is part of and groups that user owns. Able to display the User Interface for the Groups manage using BootstrapVue.

Still, needed to add paginators in the backend and models on the front end. Also, needed to add integrations on backend to Airavata API Endpoints.

Progress will be continued in Assignment 7

### Evaluation  
The initialized Vue App with new components was tested in local using fake data. The user interface is looking as expected.

### Related Wiki  
https://github.com/airavata-courses/stephenpaul/wiki/Assignment-6

## Assignment 7

### Problem Statement  

> **AIRAVATA-DJANGO-PORTAL**

**Issue Type:** Improvement

**JIRA Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2610

** TODO **:
Redesign the Groups User Interface to write new Vue JS Components for displaying the groups UI.
Add UI for performing CRUD operations on the groups UI.
Add Pagination to the back-end Django modules for groups as well as write models for groups in the frontend.
Integrate the backend groups with Airavata API Endpoints.

Continuation of the work on Groups UI Using the Vue Components as well as leveraging Django Framework to access the Airavata API.

### Solution Method  
**Pull Request:** https://github.com/apache/airavata-django-portal/pull/6  

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/group-manager.png]]

* Added Models for the groups UI on the front end of Django Portal.
* Added Paginators on the backend of Django Portal.
* Added UI for create, edit and delete groups functionality.

### Evaluation  
The serializer and paginators are working with some Airavata API Endpoints. Facing some issues with integrating some functionalities with Airavata API like creating, deleting. Indexing and paginating the list of groups (groups a user belongs) is done. An endpoint for (groups user own) is missing and need to implement that to complete the groups UI Module. 
In future, need to use a utility which handles serialization automatically instead of manually creating one. So need to refactor this code.

### Related Wiki  
https://github.com/airavata-courses/stephenpaul2727/wiki/Assignment-7





