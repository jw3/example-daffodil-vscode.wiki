## Build and Run as a developer 

* Clone the project [https://github.com/jw3/example-daffodil-vscode.git](https://github.com/jw3/example-daffodil-vscode.git)
* Open the project folder in VS Code.
* Run `yarn` to update the local dependencies.
* Press `F5` (or launch "Extension" under the "Run and Debug" pane) to build and launch the extension in another VS Code window.
* In that newly loaded window, named "sampleWorkspace", you can then debug schema files using the local version of the extension.

The local extension downloads and caches the Daffodil debugger corresponding to the latest extension release. If you want to test a _local_ version of the Daffodil debugger, you need to:
* add `"useExistingServer": true` to the configuration in your `launch.json` in the sample workspace;
* launch the backend debugger locally, using a launch configuration like below:
    ```
    {
      "type": "scala",
      "name": "DAPodil",
      "request": "launch",
      "mainClass": "org.apache.daffodil.debugger.dap.DAPodil",
      "args": []
    }
    ```
    This will start the debug adapter and await a connection from the extension (usually on port 4711); and
* debug your schema file, as long as it has the `useExistingServer` setting above.