### Welcome to the db-sql-devops-deploy-project wiki!

Introduction: <br>
This wiki provides a step-by-step guide on deploying an Azure SQL Database using Azure DevOps. It covers essential stages including code editing in Visual Studio Code, setting up CI/CD pipelines in Azure DevOps, and validating the deployment with an Azure SQL query.

1. Code Preparation in Visual Studio Code <br>
Description: Begin by writing and editing your database table in Visual Studio Code. Added TestColumn3 to Customer table.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/101adb0f-0c53-457b-b0db-82f6e84c8362)

2. Pushing Code to GitHub <br>
Description: After editing, push your code to a GitHub repository.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/0ea7fee1-515f-49ae-9b3f-e649be60106c)

3. Verifying Continuous Integration (CI) Success in Azure DevOps <br>
Description: Confirm that the CI pipeline in Azure DevOps runs successfully. Code is scanned for secrets using GitGuardian and Mend Bolt extension for security vulnerabilities.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/a65b227f-5765-4c1b-b214-c10197918a75)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/c4cca0b3-3335-49eb-bdc1-a8c6c6137446)


4. Verifying Continuous Deployment (CD) Success in Azure DevOps and deploying Dacpac to Azure SQL Server. <br>
Description: Confirm the successful execution of the CD pipeline in Azure DevOps.
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/6f266d6d-7b54-4add-8c4f-145c7c8a4d60)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/3590ceda-63a9-41c3-b405-2a7b89f20b4f)

5. Validating Deployment
Description: Authenticate the deployment with an Azure SQL query. <br>
![image](https://github.com/mb-infrasyst/db-sql-devops-deploy-project/assets/45152194/b32ac0ee-e055-4dca-847a-f3b22fbd3769)

Conclusion: <br>
This comprehensive guide demonstrates the process for deploying an Azure SQL Database, highlighting the effective use of Azure DevOps for automation and reliability.

This POC is base on the following tutorial: <br>
https://medium.com/@sumindaniro/use-azure-devops-to-deploy-an-azure-sql-database-2c79570829cf

