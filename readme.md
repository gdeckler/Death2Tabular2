# Death 2 Tabular 2.0.0 User Manual

**Windows x64** · Desktop editor and command-line interface

Use Death 2 Tabular to edit semantic models, write DAX and C# scripts, and deploy to Analysis Services or Power BI. Press **F1** in the editor to open this guide offline.

## Contents

1. [Getting started](#getting-started)
2. [Open, save and reopen](#open-save-and-reopen)
3. [Model tree and properties](#model-tree-and-properties)
4. [Search Results](#search-results)
5. [Expression Editor and DAX](#expression-editor-and-dax)
6. [Live DAX and connections](#live-dax-and-connections)
7. [Import and deploy](#import-and-deploy)
8. [Deploy to Power BI](#deploy-to-power-bi)
9. [Translations and perspectives](#translations-and-perspectives)
10. [Best Practice Analyzer](#best-practice-analyzer)
11. [Keyboard shortcuts](#keyboard-shortcuts)
12. [C# scripting reference](#c-scripting-reference)
13. [CLI reference](#cli-reference)
14. [Installation and recovery](#installation-and-recovery)

## Before you start

- **Install or upgrade.** Close the editor and run `Death 2 Tabular Setup - v2.0.0.exe`. For upgrades, keep the existing installation scope. Choose **All accounts** for Power BI ribbon integration.
- **Run without installing.** Open `Death 2 Tabular - v2.0.0.exe`.
- **Use the CLI.** Keep `Death 2 Tabular CLI - v2.0.0.exe` separately. In the [CLI examples](#cli-reference), set `$cli` to the path of this executable.
- **Prepare for offline use.** The Microsoft client packages are separate downloads. See [Installation and recovery](#installation-and-recovery) before using a disconnected PC.
- **Protect your work.** Back up models outside the working directory before upgrading. Rolling back the application leaves saved model changes in place.

## Getting started

Open a semantic model, select an object in the tree and edit its expression or properties. Press `F1` to return to this offline guide. Search by a command, shortcut or task.

### Try a measure rename

1. Use **File > Open file** to open a copy of a BIM file. Expand **Model > Tables** and choose a table with a measure.
2. Click the measure name, press `F2`, enter a new name and press `Enter`. Inspect a dependent expression to check its references.
3. Use `Ctrl+Z` and `Ctrl+Y` with the tree focused to undo and redo the rename. Choose **File > Save as** to keep a separate copy.

### Connect to a running model

Choose **File > Open from server**. Pick a local instance or enter a server address, choose a catalog and open the model. Use a copy for experiments. Saving a live model can change the server.

### First run

The desktop and CLI acquire two Microsoft Analysis Services packages per Windows account. For offline setup, see Installation and recovery.

## Open, save and reopen

### File formats

Use Open file for a BIM model or Power BI template. Use Open folder for a TMDL or split JSON model. To work on a PBIX, open the report in Power BI Desktop and connect to the running instance.

### Keep an original

Use **File > Save as** for a separate file, or **Save TMDL folder** or **Save split folder** for version control. Pick an empty destination for a first export. PBIT output requires a PBIT source to preserve the report package.

### Verify a change

After saving, use **File > Reopen** to read the saved file or folder again. Check names, DAX references and display folders. Keep a backup before converting formats. Use **File > Recent files** to return to a previous path.

For folder models, choose a backup folder outside the model in **File > Preferences**. Before saving, close other tools writing to the same folder. The editor reopens the staged model before replacing the original. Unrelated files follow a split table when its identity can be matched. Look under `Preserved files/tables` for notes from removed or unmatched table folders. Resolve file conflicts or save to a new folder.

To recover a folder backup, extract its ZIP to a new, empty directory. Open that copy and verify the tables, expressions and notes before replacing any files. If Windows stopped during a folder swap, preserve any neighboring `.death2tabular-…-backup` folder. Work on a copy and verify it before restoring. Live metadata backups open as detached models and do not include data rows.

## Model tree and properties

### Select and organize

Click an arrow to expand or collapse a branch. Click an object name to show its properties. Use `Ctrl+click` for several compatible objects and `Shift+click` for a range. `Ctrl+A` selects peers with the tree focused.

### Create or change an object

Right-click the destination and choose **Create new**, or use Model. The available choices depend on the selection, model compatibility and write access. For a measure, select the table, create the measure, name it and enter DAX.

### Edit nested properties

Expand a collection such as Annotations in Properties. Inspect the entries before changing a value. For display folders use a backslash between levels, for example `Finance\Revenue`.

### Clipboard

Focus the tree to copy model objects. Choose a compatible destination before pasting. Focus a text editor to copy or paste text instead. Review the names of new objects before saving.

## Search Results

Type in the model tree filter. **View > Search Results** controls how matches appear. You can change modes while a filter is active. Clearing it restores the normal tree.

### Child Items

Find individual objects and keep their hierarchy. Search for Amount to see matching columns and measures under their tables. A measure can also match its qualified name.

### Parent Items

Find a table or display folder and show its visible contents. Search for Sales to see columns such as Quantity inside a table named Sales. A child name alone does not select its entire parent.

### Flat Results

Show matches in one list without the surrounding tree. Use this to compare similarly named objects across tables. Enable **View > Metadata columns** to see more information.

### Troubleshooting

`Ctrl+Shift+F` pauses or restores the current filter. If a column or measure is missing, check the object type, Hidden objects, perspective and filter settings.

## Expression Editor and DAX

### Choose the expression

Select a measure or calculated object. Use **View > Expression Editor** to return from another editor. When more than one expression is available, check the expression selector before typing.

### IntelliSense

Use `Ctrl+Space` to request suggestions. **View > Automatic IntelliSense** controls automatic suggestions. Check the argument order in the function signature. For a measure on a Sales table with an Amount column, try this expression.

```dax
SUM ( 'Sales'[Amount] )
```

### Edit and check

Use `Ctrl+F` to find text, `Ctrl+H` to replace and `Ctrl+G` to move to a line. Apply the change and inspect any diagnostics. `F6` invokes the DAX formatter and `Ctrl+F6` requests short lines. Check your data policy before using an external formatter.

## Live DAX and connections

### Select the target

Use **File > Open from server** or **Tools > Local connections**. For Power BI Desktop, match the report name and current port. For Analysis Services, choose the default or named instance. Select the database explicitly.

### Test a query

Choose **View > Live DAX** and check the server and catalog. Run this one-row query to check connectivity without using your tables.

```dax
EVALUATE ROW("Answer", 6 * 7)
```

The result should have one column named Answer and one row containing 42. A query reads the connected model. Unsaved changes in the editor may differ.

### Resolve a conflict

If the server changed since opening, save a local copy of your work before reloading. Compare both versions and reapply the edits you want to keep. A reload can discard changes. If a local report has restarted, discover the current port again.

## Import and deploy

### Bring in SQL tables

Use **Model > Import Tables**. Choose the database connection and catalog. Select the source tables, review columns and check data types and names before completing the import. Review partitions and expressions before saving.

### Deploy a model

Use **Model > Deploy**. Verify the destination server and database. Review options for data sources, partitions, roles and members before continuing. Keep a backup before replacing an existing database.

### Check the outcome

Review deployment messages, dependencies and unprocessed objects. A successful metadata deployment can still require a refresh. Power BI features and DAX functions may be unavailable on a different Analysis Services engine.

## Deploy to Power BI

### Set up workspace discovery

Workspace discovery is optional. The installer does not install PowerShell or the Power BI module. For the tested configuration, install 64-bit PowerShell 7 from Microsoft Store or the standard Microsoft installer. Open PowerShell 7 as your regular Windows user. Install Microsoft's signed `MicrosoftPowerBIMgmt.Profile` module from PowerShell Gallery. Version 1.3.84 or later is required. The full Power BI module suite is optional.

```powershell
Install-Module -Name MicrosoftPowerBIMgmt.Profile -MinimumVersion 1.3.84 -Scope CurrentUser -Repository PSGallery
```

Check what is available to this account.

```powershell
$PSVersionTable.PSVersion
Get-Module -ListAvailable MicrosoftPowerBIMgmt.Profile | Select-Object Name, Version, Path
```

If you have an older version, update it and sign in again.

```powershell
Update-Module -Name MicrosoftPowerBIMgmt.Profile -Scope CurrentUser
```

An all-accounts editor installation does not share a per-user PowerShell module. Repeat setup for each user or ask your administrator to provision the signed module. A restricted machine may require your organization's approved installation process.

### Choose the destination

Open a model, then choose **Model > Deploy to Power BI**. Complete Microsoft sign-in with your work or school account. Keep the editor active while the Microsoft account window opens. If the editor stays in front for five seconds while waiting, it minimizes once and restores when discovery finishes. You can also minimize it yourself or switch to Microsoft sign-in with `Alt+Tab`. If you minimize it manually, restore it from the taskbar. The wizard lists workspaces this account can access. The wizard uses this same sign-in to check XMLA access and preview changes. If your session expires, refresh the workspace list and sign in again. The wizard limits reuse to 15 minutes. Check the displayed account before continuing.

Search by workspace name or ID. Choose a row and click Next, double-click a row, or use the arrow keys and `Enter`. **Refresh workspaces** to repeat discovery after access or capacity changes.

Shared-capacity and read-only workspaces are hidden by default. Select **Show unavailable** to see the reasons. **Capacity available** means the workspace passed the directory checks. **Needs XMLA check** means the directory did not supply complete eligibility details. Next verifies XMLA connectivity, account and model compatibility without writing a model. An empty list of semantic models can still be a valid destination.

### Review and deploy

`Enter` a new semantic model name or select an existing one. Choose Next, review the options and select **Generate preview**. Confirm the correct workspace and model before choosing **Deploy new database** or **Replace database**. For a replacement, choose a backup folder and type the exact target name. Discovery and preview do not prove write access. The service must allow XMLA read/write and your account must have permission to deploy.

Deployment publishes model metadata. PBIX report pages stay in the report. Check credentials and refresh the deployed model. For an incremental refresh policy, load historical partitions before relying on the incremental window.

### Troubleshooting

Upgrade RC17 builds 0.1.377 and 0.1.378 to 0.1.381 or later if the Microsoft prompt is missing or Next reports that interactive authentication is unavailable. Check your version under **Help > About**. If sign-in fails, check for a Microsoft prompt and verify PowerShell and the module version under the same Windows account. If module signature or execution policy checks fail, ask your administrator for a trusted installation. Do not disable security policies. The setup uses the standard public Power BI service.

To connect without workspace discovery, choose **Enter XMLA endpoint** or **Model > Deploy**. Paste the workspace connection URL from Power BI and choose **Microsoft Entra MFA**. Use this path for a guest tenant or a workspace the picker cannot resolve. The PowerShell module is not required for manual XMLA, offline model editing or CLI deployment.

## Translations and perspectives

### Translations

Select a culture under Translations. Use the Translation menu to import or export translation JSON. Export a copy before making bulk changes. Check the translated captions and display folders, then switch back to the base names to confirm the underlying objects.

### Perspectives

Use Perspectives to organize model views. Check the active perspective when objects seem to disappear. A perspective controls visibility for browsing. Configure roles separately for data security.

## Best Practice Analyzer

### Run the analyzer

Open a model and choose **Tools > Best Practice Analyzer** or press `F10`. Review each finding against the selected object and its rule. A finding may be intentional for your model.

### Manage rules

Choose **Tools > Manage BPA rules** to review rule collections. Import a trusted JSON file or use the repository options when online. **Quick analysis with rule file** lets you check a specific set of rules.

### Review fixes

Read any fix script before applying it. Test on a copy, inspect the resulting model and run the analyzer again. Organization policies can limit downloads or script execution.

## Keyboard shortcuts

### Files and navigation

| Shortcut | Action |
| --- | --- |
| `Ctrl+N` | New model |
| `Ctrl+O` | Open file |
| `Ctrl+Shift+O` | Open from server |
| `Ctrl+S` | Save |
| `Alt+Left` / `Alt+Right` | Previous or next object |
| `F1` | User manual |

### Tree shortcuts

| Shortcut | Action |
| --- | --- |
| `F2` | Rename the selected object |
| `Ctrl+Shift+F` | Pause or restore the active filter |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Measures, columns, hierarchies |
| `Ctrl+4` / `Ctrl+5` | Display folders, hidden objects |
| `Ctrl+6` / `Ctrl+7` | Partitions, calendars |
| `Ctrl+F1` | Metadata columns |
| `Ctrl+F2` | Sort alphabetically |
| `Ctrl+F3` | All object types |

### Editing and tools

| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` / `Ctrl+Y` | Undo or redo in the active context |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut, copy or paste |
| `Ctrl+A` | Select text or tree peers |
| `Ctrl+F` / `Ctrl+H` / `Ctrl+G` | Find, replace, go to line |
| `Ctrl+Shift+C` / `Ctrl+Shift+U` | Comment or uncomment |
| `Ctrl+Space` | IntelliSense |
| `F5` | Run in the script editor |
| `F6` / `Ctrl+F6` | Format DAX with standard or short lines |
| `F10` | Best Practice Analyzer |
| `Esc` | Close Help |

## C# scripting reference

Choose **View > C# Script Editor**. Run trusted scripts only. Scripts can use local files and external services under your account. Undo cannot reverse external effects.

### Inspect a selection

Model exposes the tabular model. Selected provides the active selection. Use `Selected.Measures`, `Selected.Columns` or `Selected.Tables` to iterate over a specific type. Select a measure and press `F5` to run this example.

```csharp
foreach (var m in Selected.Measures)
    Output(m.Name + " = " + m.Expression);
```

### Modify a copy

This example requires a table named Metrics. Check that the names are unused first. Review changes before saving.

```csharp
var table = Model.Tables["Metrics"];
table.AddMeasure("Example", "1", "Examples");
Model.RenameMeasure("Metrics", "Example", "Example Count");
```

### Messages and results

`Output(value)` prints a result. Info, Warning and Error report messages. Review the script output and the line number for a compile error. A successful model edit can be undone as a single change.

### Query a live connection

`EvaluateDax` returns a scalar. `ExecuteDax` returns a `DataSet` for a tabular query. Dispose the reader returned by `ExecuteReader` before starting another command.

```csharp
Output(EvaluateDax("6 * 7"));
```

## CLI reference

Use the separate CLI executable in PowerShell. Replace the path below with the filename you downloaded. Use quotes around paths and names containing spaces.

```powershell
$cli = '.\Death 2 Tabular CLI.exe'
& $cli --version
& $cli --help
```

### Files and automation

Use a different output path for rename. Check the exit code before continuing. The example assumes a Metrics table with a Base Metric measure.

```powershell
& $cli inspect .\source.bim
& $cli rename .\source.bim .\copy.bim Metrics 'Base Metric' 'New Metric'
& $cli export .\copy.bim tmdl .\definition
& $cli analyze .\source.bim .\rules.json
& $cli run-script .\source.bim .\task.csx .\out.bim
```

### Server queries

Use `local-models` to discover endpoints. Replace the example port and database name. A final dash reads the expression or query from standard input.

```powershell
& $cli local-models
$server = 'localhost:12345'
& $cli catalogs $server
'6 * 7' | & $cli scalar $server 'CatalogName' -
'EVALUATE ROW("Answer", 42)' | & $cli query $server 'CatalogName' -
```

### CI switches

`-S` runs a script. `-B` writes a BIM. `-F` exports a split folder. `-TMDL` exports TMDL. `-AX` runs Best Practice Analyzer rules. `-T` writes a TRX report. `-V` selects Azure DevOps output in a pipeline.

```powershell
& $cli .\source.bim -B .\copy.bim -AX .\rules.json -T .\result.trx
if ($LASTEXITCODE -ne 0) { throw 'Model check failed' }
```

## Installation and recovery

### Power BI ribbon

Choose **All accounts** during setup and enable the Power BI Desktop External Tools option. Close and restart Power BI Desktop after installation. With **Just me**, shared registration is unavailable.

### Offline client packages

The first model operation needs `Microsoft.AnalysisServices` and `Microsoft.AnalysisServices.AdomdClient`, version 19.117.0. For an offline PC, provide both original NuGet packages in a folder and set `D2T_PACKAGE_SOURCE` to that folder. Run the CLI with `--prepare-runtime` under each account that will use the editor.

### Repair or uninstall

Close the application and run setup again with the original scope to repair missing files. Leave `Uninstall.exe` and the hidden `installed.txt` receipt in place. Use **Windows Settings > Apps > Installed apps** to remove the program. To roll back, keep the previous installer and use the same installation scope. To return to RC10 or earlier, uninstall the current version first because those installers used a different uninstaller filename.

### Support details

Open **Help > About Death 2 Tabular** for the version. Include the version, file format and steps to reproduce a problem. Remove credentials, server names and sensitive model data before sharing diagnostics.
