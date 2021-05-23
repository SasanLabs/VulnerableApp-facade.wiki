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
         "LevelInformation":[
            {
               "Level":"LEVEL_1",
               "Variant":"UNSECURE",
               "UriTemplate": ["/LEVEL_1/CI_Level1.js", "/LEVEL_1/CI_Level1.css", "/LEVEL_1/CI_Level1.html"],
               "Hints":[
                  {
                     "VulnerabilityTypes":[
                        "COMMAND_INJECTION"
                     ],
                     "Description":"\"ipaddress\" query param's value is directly executed."
                  }
               ]
            }
         ]
      }
   ]
}
```
```javascript
export interface VulnerabilityType {
  /**
   * Represents identifier type of Vulnerability like CWE or WASC or any other.
   * We have not restricted to anyone type of the identifier as there is no standard which covers
   * all the types of Vulnerabilities.
   */
  identifierType: string;

  /**
   * E.g. WASC-1
   */
  value: string;
}

/**
 * Hints are to help user to crack the vulnerability level
 */
export interface Hint {
  vulnerabilityTypes: Array<VulnerabilityType>;
  description: string;
}

export enum ResourceType {
  //HTML is sufficient for the server side languages
  // which returns the html with extensions as ".php" or ".jsp" etc
  HTML,
  JAVASCRIPT,
  CSS,
}

export class ResourceURI {
  resourceType: ResourceType = ResourceType.HTML;
  isAbsolute: boolean = false;
  uri: string = "/";
}

export interface ResourceInformation {
  htmlResource: ResourceURI;
  staticResources: Array<ResourceURI>;
}

/**
 * Information about the Level present in the Vulnerability.
 * TODO we can work more on things like difficulty levels or scores etc. But currently those
 * things are out of scope of the VulnerableApp-Facade.
 */
export interface LevelInformation {
  /**
   * Identifier of the Level.
   * As this is shown in the UI so we have a convension what it is of the formation LEVEL_*
   * where * represent the number identifier like LEVEL_1, LEVEL_2 etc.
   */
  levelIdentifier: string;

  /**
   * Represents whether the level is SECURE or UNSECURE.
   * This might not be needed for general applications but in case a vulnerable
   * application needs to send few secure implementations too such that scanners
   * are evaluated for false positives.
   */
  variant: string;

  hints: Array<Hint>;

  /**
   * As we know that VulnerableApp-Facade will be building the skeleton
   * so to load the UI of the actual Vulnerable Application we need to inject the
   * Html inside the Skeleton. This Resource Information provides that information.
   */
  resourceInformation: ResourceInformation;
}

export interface VulnerabilityDefinition {
  /**
   * Name of the Vulnerability.
   * This will be shown in the UI and expectation is that it should be human readable.
   */
  name: string;
  /**
   * Unique identifier for each Vulnerability inside an Application
   */
  id: string;
  /**
   * Description about the Vulnerability.
   * This will be shown in the UI and as it describes the vulnerability, it should be human readable.
   */
  description: string;

  /**
   * VulnerabilityTypes represents the different standard identifier for one vulnerability.
   * For example: WASC-01 and CWE-287 both represent Insufficient Authentication vulnerability hence
   * both will be added here.
   */
  vulnerabilityTypes: Array<VulnerabilityType>;

  /**
   * Information about each level present under the vulnerability
   */
  levels: Array<LevelInformation>;
}

/**
 * Represents the VulnerableApplications entire state.
 */
export interface ApplicationState {
  applicationName: string;
  vulnerabilityDefinitions: Array<VulnerabilityDefinition>;
}

/**
 * Global State representing the entire data of the application.
 */
export interface GlobalState {
  applicationData?: Array<ApplicationState>;
  activeApplication?: string;
  activeVulnerability?: string;
  activeLevel?: string;
  isSuccessfullyLoaded: boolean;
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


