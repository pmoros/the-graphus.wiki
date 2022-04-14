# Flask Python Framework
## Virtual Environment
Using environments makes it easier to manage dependencies, for this reason, we define three different environments.

1. **Production (base):** This environment contains all the dependencies that the application requires once it is running.
2. **Development:** Contains dependencies that may help during the development process like linting, formatting, bug spotting, etc.
3. **Testing:** Contains what is necessary to perform the different tests and QA report.

These environments are defined as a set of required libraries in the _requirements_ folder, where each one has a corresponding file. To create your environment, you will need to.
1. Use `virtualenv venv` to create the _venv_ folder with the virtual environment
2. Then run the corresponding `activate` script in your venv folder 
3. Once this has been done, install the corresponding dependencies using `pip install -r my_requirements.txt`

Several requirements have been defined within the folder requirements.
1. **Base:** These are the production requirements.
2. **Development:** Has requirements such as formatters and linters.
3. **Testing:** Specifies the requirements that are needed in order to perform tests and static analysis.

## VSCode Environment
### Launch
```javascript
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [        
        
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```
### Settings
```javascript
{
    "python.defaultInterpreterPath": "path_to_python_executable_in_venv",    
    "editor.formatOnSave": true,
    "editor.formatOnPaste": false,
    "python.formatting.provider": "black",
    "python.testing.unittestArgs": [
        "-v",
        "-s",
        "./tests",
        "-p",
        "test_*.py"
    ],
    "python.testing.pytestEnabled": false,
    "python.testing.unittestEnabled": true,
    "yaml.schemas": {
        "https://json.schemastore.org/github-workflow.json": "file:path_to_working_folder/.github/workflows/build.yml"
    }
}
```
