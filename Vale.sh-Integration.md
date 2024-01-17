This repository uses [vale.sh](https://vale.sh/) to help tech writers and contributors adhere to Microsoft's writing styling guidelines. **Vale** is a command-line tool that allows you to check your writing for grammar and spelling errors against a set of style rules. 

## Vale configuration
To use Vale linting in this project, the repository has already been configurated with the `.vale.ini` file, which contains the set of rules to check against. For more information about these rules, see [Vale configuration](https://vale.sh/docs/topics/config/).

This repository is configured to follow the [Microsoft Styling Guide](https://learn.microsoft.com/en-us/style-guide/welcome/). Styling configuration can be found at [styles/Microsoft](https://github.com/Azure/arc_jumpstart_docs/tree/canary/.github/styles/Microsoft). 

## Vale + Visual Studio Code Integration
To integrate Vale with Visual Studio Code, you can use the [Vale VSCode](https://marketplace.visualstudio.com/items?itemName=ChrisChinchilla.vale-vscode) extension. Follow the steps below to complete the Vale installation and use the extension:

1. Install the [vale.sh cli](https://vale.sh/docs/vale-cli/installation/).
1. Open Visual Studio Code and click on the **Extensions** icon on the left-hand side of the window to navigate to the **Extensions Marketplace**.
1. Search for **"Vale VSCode"** in the search bar and install the extension by clicking on the "Install" button.
1. After installation, restart the Visual Studio Code instance.
1. Ensure that you have a Vale configuration available within your project. Configuration should be already created under `docs\.vale.ini`.
1. Start using Vale to lint your content. Open a file in Visual Studio Code and Vale.sh will run automatically. Any errors or warnings will be displayed in the **Problems** output tab at the bottom of the Visual Studio Code window.

## Vale CI Integration
