Threats Manager Platform supports various types of Extensions. If you need to understand what are Extensions and the generic aspects of creating your custom Extensions, please refer to [[What is an Extension]].



# Standard Extensions

Standard Extensions are defined in ThreatsManager.Interfaces. They are the foundation of the Threats Manager Platform and provide some of the most important functions. This section describes them all.

| Extension Name                   | Main Interface                   | Description                                                  |
| -------------------------------- | -------------------------------- | ------------------------------------------------------------ |
| Before Save Processor            | [[IBeforeSaveProcessor]]         | Extension called before the Threat Model is saved.           |
| Configuration Panel Factory      | [[IConfigurationPanelFactory]]   | Base interface representing a Configuration Panel Factory, that is a creator of Panels to extend the Configuration interface. |
| Context Aware Action             | [[IContextAwareAction]]          | Context Aware Actions are used to show context actions.      |
| Extension Initializer            | [[IExtensionInitializer]]        | Initializer executed when the Extension is loaded.<br>They are typically used to allow deserialization of Json properties. |
| Initializer                      | [[IInitializer]]                 | Initializers are used to provision initial data to new Threat Models.<br>This extension is complementary to Post-Load Threat Model Processor. |
| List Provider                    | [[IListProviderExtension]]       | List Providers are used by some types of Property Types (List and Multi List) to provide values from which the user is supposed to select from. |
| Main Ribbon Button               | [[IMainRibbonExtension]]         | The Main Ribbon Buttons define features that can be executed by clicking a button in the main interface.<br>Even if the name refers to a specific type of interface, there is no real need to rely on a Ribbon, provided that the Host application is able to surface such Extensions in some way. |
| Package Manager                  | [[IPackageManager]]              | Package Managers are used to support different storages.<br><br>**Important**<br>Package Managers are subject to change. |
| Panel Factory                    | [[IPanelFactory]]                | Panel Factories create Panels that represent interfaces in WinForm-based clients, like Threats Manager Studio.<br>Different types of interfaces would require different Extensions. |
| Post-Load Threat Model Processor | [[IPostLoadProcessor]]           | Extension executing additional actions as soon as the Threat Model has been loaded.<br>This extension is complementary to Initializers. |
| Property Schemas Extractor       | [[IPropertySchemasExtractor]]    | Property Schemas Extractors are used to get references to the Property Schemas used in the various Json Properties defined in some Extensions Container.<br>An example is represented by the AutoThreatGen extension container, which stores rules associated to Threat Types and Mitigations. Those rules may refer other property in Property Schemas, which are identified with this Extension.<br>This extension is complementary to Property Schema Updaters. |
| Property Schemas Updater         | [[IPropertySchemasUpdater]]      | Property Schemas Updaters are used to propagate changes to the Property Schema to Json Properties where those Schemas are used.<br>An example is represented by the AutoThreatGen extension container, which stores rules associated to Threat Types and Mitigations and as a result need to receive changes to those Property Schemas.<br>This extension is complementary to Property Schemas Extractors. |
| Property Viewer Factory          | [[IPropertyViewerFactory]]       | Factory to create Property Viewers.<br />Those are used to create custom viewers for Property Types. |
| Settings Panel Provider          | [[ISettingsPanelProvider]]       | Interface used to extend the configuration interface with specific pages. |
| Status Info Provider             | [[IStatusInfoProviderExtension]] | Status Info Providers are used to show counters and other information in the Status Bar. |



# Extensions defined in the ThreatsManager.Extensions.Client 

| Extension Name               | Main Interface                  | Description                                                  |
| ---------------------------- | ------------------------------- | ------------------------------------------------------------ |
| Chart Placeholder            | [[IChartPlaceholder]]           | Placeholder manager for Reporting, to replace the placeholder with a Chart. |
| Residual Risk Estimator      | [[IResidualRiskEstimator]]      | Residual Risk Estimator are used to implement the logic to estimate the Risk and the Residual Risk. |
| Roadmap Filter Provider      | [[IRoadmapFilterProvider]]      | Additional filters for the Roadmap Panel.                    |
| Roadmap Property Provider    | [[IRoadmapPropertyProvider]]    | Property Provider used to provide properties for the items in the Roadmap Panel. |
| Text Enumeration Placeholder | [[ITextEnumerationPlaceholder]] | Placeholder manager for Reporting, to replace the placeholder with an enumeration of strings. |
| Text Placeholder             | [[ITextPlaceholder]]            | Placeholder manager for Reporting, to replace the placeholder with text. |



# Extensions defined in the ThreatsManager.DevOps

| Extension Name           | Main Interface              | Description                                                  |
| ------------------------ | --------------------------- | ------------------------------------------------------------ |
| DevOps Connector Factory | [[IDevOpsConnectorFactory]] | Factory to create a Connector to a DevOps/Bug Tracking software like Azure DevOps, GitHub or Jira. |



# Extensions defined in the ThreatsManager.Quality

| Extension Name   | Main Interface       | Description                                                  |
| ---------------- | -------------------- | ------------------------------------------------------------ |
| Quality Analyzer | [[IQualityAnalyzer]] | Interface that defines a module to analyze the Threat Model and determine potential quality issues. |



