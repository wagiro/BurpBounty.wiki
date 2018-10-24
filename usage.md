# BurpBounty Usage:

## Config section

* **Profile Manager**: you can manage the profiles, enable, disable o remove any of them.
* **New Profile**: you can create new profile.
* **Select Profile**: you can choose any profile, for modify it and save. 
* **Profiles reload**: you can reload the profiles directory, for example, when you add new external profile to directory.
* **Profile Directory**: you choose the profiles directory path.
* **Name**: The profile name.
* **Author**: The author of profile information (like twitter, email, etc)


![GitHub Logo2](https://github.com/wagiro/BurpBounty/blob/master/images/ProfileManager.png)



## Payloads
* You can add many payloads as you want.
* Each payload of this section will be sent at each entry point (Insertion points provided by the burp api).
* You can link a payload to a txt file using the load button. When the txt file is updated, the payloads will be updated automatically.
* You can use BurpCollaborator in your payloads through "{BC}" token:  ping -c 2 {BC}
* You can use delay commands (like sleep, wait for delay, etc) in your payloads, and then in grep options, you can specify the timeout delay.

### Payload Options:
* **Payload position**: You can choose if you want replace or append the payload for original request.
* **String replace**: You can replace any payload string with another. (for example FILE with /etc/passwd).
* **Space encode**: You can choose the space character encoding. By default is "+".
* **URL-Encode these characters**: You can put all characters that you want encode with URLEncode.
* You can choose multiple encoders. For example, if you want encode the string alert(1), many times (in descendent order):
  1. **Plain text**: alert(1)
  2. **HTML-encode all characters**: &#x61\;&#x6c\;&#x65\;&#x72\;&#x74\;&#x28\;&#x31\;&#x29\;
  3. **URL-encode all characters**: %26%23%78%36%31%3b%26%23%78%36%63%3b%26%23%78%36%35%3b%26%23%78%37%32%3b%26%23%78%37%34%3b%26%23%78%32%38%3b%26%23%78%33%31%3b%26%23%78%32%39%3b
  
  4. **Base64-encode**: JTI2JTIzJTc4JTM2JTMxJTNiJTI2JTIzJTc4JTM2JTYzJTNiJTI2JTIzJTc4JTM2JTM1JTNiJTI2JTIzJTc4JTM3JTMyJTNiJTI2JTIzJTc4JTM3JTM0JTNiJTI2JTIzJTc4JTMyJTM4JTNiJTI2JTIzJTc4JTMzJTMxJTNiJTI2JTIzJTc4JTMyJTM5JTNi



## Grep - Match
* For each payload response, each string, regex or payload (depending of you choose) will be searched with the specific Grep Options.
### Grep Type:
  * **Simple String**: search for a simple string or strings
  * **Regex**: search for regular expression
  * **Payload**: search for payloads sent
  * **Payload without encode**: if you encode the payload, and you want find for original payload, you should choose this

### Grep Options:
  * **Negative match**: if you want find if string, regex or payload is not present in response
  * **Case sensitive**: Only match if case sensitive
  * **Not in cookie**: if you want find if any cookie attribute is not present when cookie is set
  * **Exclude HTTP Headers**: Only match if it's in the body request
  * **Only in HTTP Headers**: Only match if it's in HTTP headers
  * **Content type** (or negative match): you can specify one or multiple (separated by comma) content type to search the string, regex or payload. For example: text/plain, text/html, ...
  * **Response Code** (or negative match): you can specify one or multiple (separated by comma) HTTP response code to find string, regex or payload. For example. 300, 302, 400, ...
 * **Timeout =>**: You can specify the timeout for payload request, in seconds, up or equal to value.


## Redirections
You can choose four options:
* **Never**: You never follow the redirects.
* **On-site Only**: You only follow if the domain is the same of the previous request.
* **In-Scope Only**: You only follow if the domain is in the scope.
* **Always**: You always follow the redirects.

In **Max Redirections** you can set the maximum redirects you want follow.


## Write an Issue
* In this section you can specify the issue that will be show if the condition match with the options specified.
* Issue Name
* Severity
* Confidence 
* And others details like description, background, etc.


## Examples of vulnerabilities that you can found

So, the vulnerabilities identified, from which you can make personalized improvements are:


### Active Scan:

* XSS reflected and Stored
* Blind XSS
* SQL Injection error based
* Blind SQLi time based
* XXE
* SSRF
* Command injection
* Blind command injection
* Open Redirect
* Local File Inclusion
* Remote File Inclusion
* Path Traversal
* LDAP Injection
* ORM Injection
* XML Injection
* SSI Injection
* XPath Injection
* etc

### Passive Scan

* Security Headers
* Cookies attributes
* Software versions
* Error strings
* In general any string or regular expression.



### For example videos please visit our youtube channel:

* [YouTube](https://www.youtube.com/channel/UCSq4R2o9_nGIMHWZ4H98GkQ/videos)


### Contributions and feature requests are welcome!