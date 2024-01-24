### Welcome to the db-sql-devops-deploy-project wiki!

Introduction: <br>
This comprehensive wiki serves as a detailed guide for deploying an Azure SQL Database using Azure DevOps. It encompasses vital steps such as code editing in Visual Studio Code, configuring CI/CD pipelines in Azure DevOps, and confirming the deployment using Azure SQL queries.

1. Code Preparation in Visual Studio 2022 <br>
Description: Initiate the process by developing and refining your database tables in Visual Studio. The example includes the addition of TestColumn3 to the Customer table.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/101adb0f-0c53-457b-b0db-82f6e84c8362)

2. Pushing Code to GitHub <br>
Description: Once editing is complete, synchronize your updates to a GitHub repository for version control and collaboration.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/0ea7fee1-515f-49ae-9b3f-e649be60106c)

3. Continuous Integration (CI) Verification in Azure DevOps <br>
Description: Ensure the CI pipeline in Azure DevOps is executed flawlessly. The code undergoes rigorous checks for secrets with GitGuardian and is scanned for vulnerabilities using the Mend Bolt extension.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/a65b227f-5765-4c1b-b214-c10197918a75)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/c4cca0b3-3335-49eb-bdc1-a8c6c6137446)


4. Continuous Deployment (CD) Verification and Azure SQL Server Deployment <br>
Description: Verify the successful execution of the CD pipeline in Azure DevOps, focusing on deploying the Dacpac to Azure SQL Server.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/6f266d6d-7b54-4add-8c4f-145c7c8a4d60)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/3590ceda-63a9-41c3-b405-2a7b89f20b4f)

5. Deployment Validation
Description: Conduct a thorough authentication of the deployment using Azure SQL queries to ensure accuracy and functionality.. <br>
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/b32ac0ee-e055-4dca-847a-f3b22fbd3769)

Conclusion: <br>
This guide meticulously outlines the deployment process of an Azure SQL Database, underscoring the strategic use of Azure DevOps for enhanced automation and operational reliability.

Reference:
This Proof of Concept (POC) is based on the following tutorial: <br>
https://medium.com/@sumindaniro/use-azure-devops-to-deploy-an-azure-sql-database-2c79570829cf

