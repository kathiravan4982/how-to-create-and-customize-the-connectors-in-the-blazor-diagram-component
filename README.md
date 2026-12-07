# How to Create and Customize the Connectors in the Blazor Diagram Component

## Project Overview
This sample demonstrates how to create and customize connectors in the Syncfusion [Blazor Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram) component. The application connects two nodes with a connector, draws a new connector at runtime using the drawing tool, and customizes the segment type, style and decorator shape of an existing connector.

## Features
- Uses the Syncfusion Blazor `SfDiagramComponent` to display nodes and connectors.
- Creates three nodes with the `Rectangle`, `Parallelogram` and `Ellipse` basic shapes and adds them through the `Nodes` property.
- Connects `node1` and `node2` with an orthogonal connector defined through `SourceID` and `TargetID`.
- Defines the connector path with `OrthogonalSegment` objects by using the `Direction` and `Length` properties.
- Sets the `Diamond` shape as the target decorator through `DecoratorSettings`.
- Draws a new straight connector at runtime when the **Draw a Connector** button is clicked, using `InteractionController` and `DrawingObject`.
- Customizes the first connector when the **Edit Connector** button is clicked by changing its `Style` and changing its `Type` to `Bezier`.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-create-and-customize-the-connectors-in-the-blazor-diagram-component.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp_DiagramConnectors.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Build the project.
5. Run the application using `Ctrl+F5`.
6. Open the application URL displayed by Visual Studio after launch.
7. Verify that the diagram with the connector is displayed, and use the **Draw a Connector** and **Edit Connector** buttons to create and customize connectors.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-create-and-customize-the-connectors-in-the-blazor-diagram-component
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the diagram with the connector is displayed, and use the **Draw a Connector** and **Edit Connector** buttons to create and customize connectors.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Diagram connectors documentation](https://blazor.syncfusion.com/documentation/diagram/connectors/connectors)
- Online demo: [Blazor Diagram connectors demo](https://blazor.syncfusion.com/demos/diagramcomponent/connectors?theme=fluent)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
