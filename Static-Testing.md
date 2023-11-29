![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Static%20Testing.png)

SonarQube is a widely used static analysis tool that helps organizations improve the quality and maintainability of their code by identifying and highlighting code issues, vulnerabilities, and code smells. It performs automated code analysis on a wide range of programming languages to detect issues early in the development process. 

To install SonarQube on a Windows system, you would typically follow these steps:

1. **Get the Requirements**:
   - Ensure that you have a compatible version of Java Development Kit (JDK) installed on your Windows machine. SonarQube requires Java to run. You can download and install the JDK from the official Oracle website or use OpenJDK.

2. **Install SonarQube**:
   - Download the SonarQube Community Edition for Windows from the official SonarQube website (https://www.sonarqube.org/downloads/).
   - Extract the downloaded archive to a directory of your choice on your Windows machine.

3. **Set Up SonarQube**:
   - Navigate to the directory where SonarQube is installed.
   - Open the `conf` folder and locate the `sonar.properties` file.
   - Configure SonarQube by editing the `sonar.properties` file as needed. This may involve specifying database settings, server settings, and other configurations.

4. **Start SonarQube**:
   - Open a command prompt and navigate to the SonarQube installation directory.
   - Run the following command to start SonarQube:
     ```
     bin\windows-x86-64\StartSonar.bat
     ```

5. **Install SonarScanner**:
   - Download the SonarScanner for Windows from the official SonarQube website (https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/).
   - Extract the downloaded archive to a directory of your choice.

6. **Set Up SonarScanner**:
   - Add the directory containing the SonarScanner executable to your system's PATH environment variable. This allows you to run `sonar-scanner` from any location in the command prompt.

7. **Analyze Code**:
   - In your project directory, create a `sonar-project.properties` file to configure the SonarQube analysis. This file typically contains information about your project and SonarQube server settings.
   - Run the SonarScanner by executing the following command in your project directory:
     ```
     sonar-scanner
     ```

8. **Check the Report**:
   - Once the analysis is complete, you can access the SonarQube web interface by opening a web browser and navigating to `http://localhost:9000` (by default).
   - Log in with the default credentials (admin/admin) or the credentials you specified during SonarQube setup.
   - You can view detailed reports on code quality, issues, and other metrics for your project within the SonarQube dashboard.

By following these steps, you can install, set up, and run SonarQube on a Windows system, allowing you to perform static code analysis and gain insights into the quality of your codebase.