Welcome to the atlas-dogs wiki!

The atlas-dogs repository creates a managed Salesforce package used to keep track of the Service dog Teams, Trainers, Team Facilitators, Volunteers, and other contacts within Atlas Assistance Dogs.  The atlas-dogs package depends on Salesforce's Non-profit Sales Pack (NPSP) as well as Volunteers for Salesforce.

The project us using SFDX to manage the code within github and develop and test using Salesforce scratch organizations.
It also makes use of CumulusCi to scaffold the organizations used to develop and test the package.

This project contains several custom objects and many custom fields, primarily on the Contact object within Salesforce.
Each contact can have several positions within Atlas, represented by a multi-select picklist called Positions.

To allow individual users to access only the contacts they are allowed to see, the package defines
groups related to the position(s) a contact, and when installed in an organization, users assigned
to these groups are given shared access to the contacts.

