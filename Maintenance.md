Welcome to the maintenance page of the wiki, here we will explain briefly our maintenance procedure:

## First things first.
As we did with the testing part, in Maintenance we will need to modify the POM file once again in order to have new features for this part.

## Inspecting the reports.
Once we have the POM file updated, we can run site:site in order to take a look at the different [reports](https://drive.google.com/drive/folders/1OU6WXNbsyS4biRRjpEkhVAyMUMl8vSfK?usp=sharing).

The most important reports are [PMD](https://drive.google.com/file/d/1av3RzYRMU7BpE58GSd4gs5QXTQH9ev-O/view?usp=sharing), [Findbugs](https://drive.google.com/file/d/1UxMvwMqNyVq4u08WKY2RluD-vvLA6Quk/view?usp=sharing) and [Checkstyle](https://drive.google.com/file/d/14zKtybbHGnmi-BnelMIw5sJk8eqoK8oZ/view?usp=sharing). For them, we have identified the actions as:
* **PMD**: corrective maintenance
* **Findbugs**: we consider divided it into 
   *  _Cuenta_: perfective maintenance
   *  _Manager_: adaptative maintenance 
* **Checkstyle**: preventive maintenance

## Diagnostic report.
This report could be found on their own section in the wiki. [Click here](https://github.com/raulvj/iso2-bank_A02/wiki/Diagnostic-report).

## Maintenance plan execution report.
This part is related to the creation of the different branches for Maintenance. As it was done with the Testing part, we will need a general Maintenance branch and another for each developer, so they can work on their own.

Details of the different issues in which the team have been working and their respective developers can be found below:
1. [Findingbugs report](https://github.com/raulvj/iso2-bank_A02/issues/14). (**_Aaron Rodríguez-Barbero González_**)
2. [Checkstyle errors](https://github.com/raulvj/iso2-bank_A02/issues/15). (**_José Calzado Piedrabuena_**)
3. [Error 'Missing Javadoc comment'](https://github.com/raulvj/iso2-bank_A02/issues/13). (**_Enrique Rodríguez Villafranca_**)
4. [PMD report](https://github.com/raulvj/iso2-bank_A02/issues/16). (**_Aaron Rodríguez-Barbero González & José Calzado Piedrabuena_**)

> (In case you are wondering why the project coordinator has no issue assigned, the reason is because he was in charge of many other things so the work was equally distributed between members. While the developers were solving errors, the project coordinator was writing the Wiki, uploading documents, creating the issues for the developers alongside reviewing the pull request, create the Maintenance plan)

Once all the issues are closed, we can now pull request all branches to the Maintenance to regenerate all reports and compare results with the ones we obtained at the beginning of the maintenance.

# Comparison: Initial state vs Final state.
If you want to check the reports on your own you can do it by clicking on: [Initial](https://drive.google.com/drive/folders/1OU6WXNbsyS4biRRjpEkhVAyMUMl8vSfK?usp=sharing) | [Final](https://drive.google.com/drive/folders/1UkyiwJuAkTbWbxcj1KqynjqmB3v8mX3-?usp=sharing)