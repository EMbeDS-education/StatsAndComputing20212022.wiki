This page explains how to install Python and the Jupyter editor in your machine.

## Install Python
1. Visit the [download page of Python](https://www.python.org/downloads/release/python-386/)
2. Download the version 3.8.X of Python for your machine
3. Install the downloaded package
    1. If requested, select 'Add Python to PATH'
    2. If requested, disable path length limit
4. Test your Python installation
   1. Open a terminal (Unix, Mac OS) or command prompt (Windows - just search for cmd)
   2. Type `python3 --version`. You should get: `Python 3.8.6`
   3. Otherwise type `python --version`. You should get: `Python 3.8.6`
      * _NOTE: In the rest of this page we will refer as `python3` to either `python` or `python3` as used in these steps_
   4. Restart your machine


## Install JupyterLab
1. Open a terminal/command prompt 
2. Install jupyter typing `python3 -m pip install jupyterlab`
   * [Optional] Update pip if a warning is provided typing `python3 -m pip install --upgrade pip`
3. [Optional] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation
   1. Open a terminal/command prompt and move to a directory where you want to store configurations for this course (__not the code__): `cd the/directory/path`
        *Note: whitespaces in this path will give problems. Avoid them*
   3. Create a new virtual environment: `python3 -m venv  env_ipdp_2021`
   4. Then activate it:
      -	Linux/Mac: `source env_ipdp_2021/bin/activate`
      -	Windows: `env_ipdp_2021\Scripts\activate`
   5. Install ipykernel: `python3 -m pip install ipykernel`
   6. Install a new kernel `python3 -m ipykernel install --user --name=env_ipdp_2021`
   7. Deactivate the virtual environment:
      -	Linux/Mac: `deactivate`
      -	Windows: `env_ipdp_2021\Scripts\deactivate.bat` 

4. [Optional] Install additional useful jupyter-lab extension
   1. Install a spell-checker for Markdown cells
      - python3 -m pip install jupyter_contrib_nbextensions
      - jupyter contrib nbextension install --user
      - jupyter nbextension enable spellchecker/main
   2. Install a debugger (only for jupyter-lab 3 or superior)
      - python3 -m pip install xeus-python notebook
  

At this point, you can start jupyter-lab in __any directory of your choice__, create a new notebook and select the kernel

## Test your system
1. Open a terminal/command prompt
2. Launch jupyter typing `jupyter-lab`
3. A web browser should open showing something like
![A screenshot of jupyter](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/jupyterlab.png)
4. Click on the Python logo with name env_intro2python2021 (or on the one named Python 3)
5. Next to '[ ]:' type `print('Hello, world!')`
![Hello, world!](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/HelloWorldBefore.png)
6. Click on the Run icon (the gray triangle above the editor). You should get:
![Hello, world!](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/HelloWorldAfter.png)