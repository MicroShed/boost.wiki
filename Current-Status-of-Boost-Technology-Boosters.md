Boost Technology Boosters are dependencies that abstract away the version and configuration details of various Java EE and Microprofile technologies. They can be incorporated into a project POM as you would normal dependencies (_with the caveat that you need to build the project locally at the moment_).

The following table will detail the availability status of the set of Boost Technology Boosters currently in development.

| technology       | EE7  | EE8  | MP 1.4 | MP 2.0 | MP 2.1 |
|------------------|------|------|--------|--------|--------|
| CDI              | No   | Yes  | No     | Yes    | No     |
| JAX-RS           | Yes  | Yes  | No     | No     | No     |
| JSON-P           | No   | Yes  | No     | Yes    | No     |
| JDBC             | Yes  | Yes  | -      | -      | -      |
| JPA              | Yes  | Yes  | -      | -      | -      |
| MP Health        | -    | -    | No     | Yes    | No     |
| MP Config        | -    | -    | No     | Yes    | No     |
| MP Rest Client   | -    | -    | No     | Yes    | No     |
| MP Open Tracing  | -    | -    | No     | Yes    | No     |

No - not available yet  
Yes - available  
Partial - api support, lacking config support 