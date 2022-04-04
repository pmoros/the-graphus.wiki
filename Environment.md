# Flask Python Framework
## Virtual Environment
Using environments makes it easier to manage dependencies, for this reason, we define three different environments.

1. **Production (base):** This environment contains all the dependencies that the application requires once it is running.
2. **Development:** Contains dependencies that may help during the development process like linting, formatting, bug spotting, etc.
3. **Testing:** Contains what is necessary to perform the different tests and QA report.

These environments are defined as a set of required libraries in the _requirements_ folder, where each one has a corresponding file. In order to create your own environment you will need to.
1. Use `virtualenv venv` to create the _venv_ folder with the virtual environment
2. Then run the corresponding `activate` script in your venv folder 
3. Once this has been done, install the corresponding dependencies using `pip install -r my_requirements.txt`