## Objective
As VulnerableApp-facade is a facade over the vulnerable applications. It exposes a contract/schema which is being implemented by the vulnerable applications. The contract is just the details about the Vulnerabilities present in the vulnerable application. 

### Introduction to the contract ?
```
{
   "VulnerableApp":[
      {
         "Id": "CommandInjection"
         "Name":"Command Injection",
         "Description":"Command injection is an attack in which the goal is execution of arbitrary commands on the host operating system via a vulnerable application. Command injection attacks are possible when an application passes unsafe user supplied data (forms, cookies, HTTP headers etc.) to a system shell. In this attack, the attacker-supplied operating system commands are usually executed with the privileges of the vulnerable application. Command injection attacks are possible largely due to insufficient input validation. <br/><br/>Important Links on Command Injection Vulnerability :<br/><ol> <li> <a href=\"https://cwe.mitre.org/data/definitions/77.html\" target=\"_blank\">CWE-77</a>  <li> <a href=\"https://owasp.org/www-community/attacks/Command_Injection\" target=\"_blank\">Owasp Wiki Link</a> </ol>",
         "VulnerabilityTypes":[
            "COMMAND_INJECTION"
         ],
         "Detailed Information":[
            {
               "Level":"LEVEL_1",
               "Variant":"UNSECURE",
               "Description":"IP Address is passed in the URL parameter named \"ipaddress\"",
               "UriTemplate": ["/LEVEL_1/CI_Level1.js", "/LEVEL_1/CI_Level1.css", "/LEVEL_1/CI_Level1.html"],
               "Hints":[
                  {
                     "VulnerabilityTypes":[
                        "COMMAND_INJECTION"
                     ],
                     "CurlPayload":"Payload is not applicable for the attack vector.",
                     "Description":"\"ipaddress\" query param's value is directly executed."
                  }
               ]
            }
         ]
      }
   ]
}
```
What is the use of this json file and how facade application uses it ?

What is the different between Id and Name fields ?
Id field is a unique value within application which is used to uniquely identify the vulnerability between the applications and Name is shown in the UI. Name is a human readable value where as Id is a unique identifier.

What does Hints field depicts ?

What does Level field depicts ?

### How is contract being used ?

### Issues

### Future goals


