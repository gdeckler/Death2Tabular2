The first model operation requires both Microsoft.AnalysisServices and Microsoft.AnalysisServices.AdomdClient at version 19.117.0.

1. Put both original NuGet packages in one folder on the offline computer.
2. Set D2T_PACKAGE_SOURCE to that folder.
3. Run the Tabular 2 CLI with the --prepare-runtime option under each Windows account that will use the editor.
