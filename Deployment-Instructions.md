Step 1: Clone the repository by entering command below into your terminal, then open TrialoftheTitans in VS Code
- `git clone https://github.com/revaturelabs/TrialoftheTitans` 

Step 2: Follow the instructions in [Package Based Development](https://docs.google.com/document/d/1nh_T9_xULUlb5IMIECa_V2v6QleW8M7A8EoOpNAm904/edit) to setup your DevHub and create a scratch org

Step 3:  Back in VS Code, run the following commands in this order:

- `sfdx force:package:install --package "CorePackage@1.0.0-1"`

- `sfdx force:package:install --package "ExamPackage@1.0.0-3"`  

- `sfdx force:package:install --package "TitanPage@1.0.0-2"`

- `sfdx force:package:install --package "HeroHubPackage@1.0.0-3"`

- `sfdx force:package:install --package "QCHubPackage@1.0.0-2"`

- `sfdx force:package:install --package "TrainerHubPackage@0.1.0-3"`

- `sfdx force:source:deploy -p .\CorePackage\main\default\profiles\`