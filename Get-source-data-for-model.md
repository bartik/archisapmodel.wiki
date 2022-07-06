- Host /usr/sap/hostctrl/exe/saphostctrl -host localhost -function GetComputerSystem -sapitsam -swpackages -swpatches
- SAP /usr/sap/hostctrl/exe/saphostctrl -host localhost -function GetCIMObject -enuminstances SAPInstance
- SAP /usr/sap/hostctrl/exe/saphostctrl -host localhost -function Listinstances
- DB /usr/sap/hostctrl/exe/saphostctrl -host localhost -function ListDatabases
- DB /usr/sap/hostctrl/exe/saphostctrl -host localhost -function ListDatabaseSystems
- DB /usr/sap/hostctrl/exe/saphostctrl -host localhost -function GetCIMObject -enuminstances SAP_ITSAMDatabaseSystem

 