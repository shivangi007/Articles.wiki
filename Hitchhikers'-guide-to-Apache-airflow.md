Apache airflow is an open source, ever evolving, not entirely painless but beautiful workflow management tool. Now, I understand that workflow management can mean almost anything, I have seen it used mostly used for ETL (Extract Transform Load) kind of operations, or Cron jobs (if you haven't moved from Cron to airflow already, you absolutely must. Thank me later). For the same reason, this post will look at only that kind of configuration issues and/or tips along side a general introduction to the technology. 

I want to add a quick disclaimer here, I am not going to talk about the basics of what airflow does or how to set it up, just about some errors that one may face while using this tool and how to even attempt to fix it. 

The installation is easy, however, what starts easy often gets complicated quickly. Follow the official documentation for the starting it up, and, below are some tips/tricks/clarifications that might come in handy for developers like me. Airflow is a great tool but it definitely has some quirks, and if I can help you navigate these for a better experience, my work here will be done. 

So here goes: 

First things first, python version. As developers, we often rush to commands for installing something and never read the fine print, I am the same way. What I learned the hard way is that it is important to read the important notes. Like in this case, Python 3.6, 3.7, 3.8 are supported but **airflow has not been tested with python 3.9**. It took me two whole days before figuring that out and it's written on the very first page on the official documentation, in clear letters. So, read what's allowed and what's not allowed and make sure you have the right versions. 


*  On to the real deal. What happens when we do `airflow initdb`. The airflow database is initialized. Now, don't confuse this with your client database. That is not what airflow initdb touches. airflow itself has a mysql database to keep track of tasks and DAGs(Directed Acyclic Graphs) for its own book keeping and meta data storage. The important thing is that we need to run two important commands before we run airflow initdb and they are as under: 

     >  `pip install PyMYSQL` (if you have both python 2 and python 3 it would be pip3)

     >  `pip install mysqlclient`

      at this point, if you don't know what pip or pip3 does then maybe you need to ask me to write an article about that, but for the 
  purposes of space, we will skip that section here and assume everyone reading it knows about the python shortcut commands and package structure. 

      Okay, we are all set to initialize airflow db and we should be good to start the airflow web server locally. `(airflow webserver -p 8080)`

* Let's move on to the next important step, installing modules. Sometimes we need modules that don't exist in our python installation. for example, in one of the DAGs I was using, I needed to use the module `requests` to process POST/GET requests. the installation did not have it, hence we did what anyone would do and installed the said module using pip3. Here is where things start to get tricky. If you have just one version of python, then this world is an awesome place to live in. However, if you have multiple versions of python in your computer, things are not as much fun. With different versions of python 3 (I had an installation of 3.6 and 3.9), pip3 may associate with the first installation or in case, you've deleted and reinstalled pip, it may associate with the more recent installation. Meanwhile, your airflow may be looking at the wrong python3. Confused? let me help with my example. 

      My latest python (needed for another project) was python3.9, hence when I re installed pip3, it associated itself with python 3.9 instead of python 3.6. Airflow was sourcing python 3.6 because it is not supported by 3.9. When I did pip3 install requests, my module was successfully installed but my airflow could never see it. So, make sure your requested modules are in the right version for more than one python installations. 


* Finally, one of the most important and mind boggling problems, what do we do if we can't find a particular configuration for airflow, like the type of scheduler and the time out values etc. there is a file called `airflow.cfg` which is generally at the root of the airflow installation and easily findable. However, what happens if we don't see it. If we don't see it, we simply create it in the airflow folder using the templates and the configuration we need. what are the config files we should look out for and where do we get most information? Following is the list of things you need to manipulate according to your own needs:


    airflow_local_settings : mostly log level information, handlers and such. 

    config.yml : almost everything we need in our airflow server is in this file, like the name suggests we have all our fields and their default values in this file. If you don't locate it in the root airflow folder, you must look in config_templates.

    default_webserver_config.py : Like the name suggests, this file is for when you need different kinds of auth for your DAGs, for example OAuth, LDAP Auth etc

    default_airflow.cfg : of course we have the default cfg file to get us started on the configuration, we can change information like what kind of scheduler we want to use, or where your pipeline folder lives. This is the most important file for our airflow server to act how we wish it to act. Think of it like the instruction manual that we give airflow to how best cater our needs. This is also the file which makes airflow a workflow management tool v/s just an ETL tool. 

     This is the template for Airflow's default configuration. When Airflow is imported, it looks for a configuration file at $AIRFLOW_HOME/airflow.cfg. If it doesn't exist, Airflow uses this template to generate it by replacing variables in curly braces with their global values from configuration.py.

* Finally, if you are using bash to find these files, and you do `which airflow` it will give you the location of the root folder in most case. However, if the installation is messed up, you will find the installation in the site packages folder of your python3 installation. That is the last tip that I shall leave you with. 

Now, obviously if you are reading and understanding this article, you're already in the weeds so I don't need to explain to you how you add your own DAGs and their respective templates. However, in case you need help, here is the [link](https://airflow.apache.org/) to the official documentation and they have done a grand job at setting people up with their product. 

Let me know your questions and comments so I can edit this space and help out fellow developers like me. 

Happy sourcing!