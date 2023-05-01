# Welcome to the cab-project-2 wiki!

## Our process
Note: The final product may differ from the phase proposals

[Phase I](https://github.com/TCNJ-degoodj/cab-project-2/blob/6972710af12535fb0be6346ae575a8adb9f4cece/docs/Phase%20I.mp4)

[Phase II](https://github.com/TCNJ-degoodj/cab-project-2/blob/6972710af12535fb0be6346ae575a8adb9f4cece/docs/Phase_II_Proposal.pdf)

[Phase III](https://github.com/TCNJ-degoodj/cab-project-2/blob/6972710af12535fb0be6346ae575a8adb9f4cece/docs/PHASEIII.pdf)

[Phase IV](https://github.com/TCNJ-degoodj/cab-project-2/blob/6972710af12535fb0be6346ae575a8adb9f4cece/docs/PHASEIV.pdf)



## Outline of Files

The main branch has 4 main files
<pre>
src
This is a folder containing setup info
</pre>

<pre>
setup.sh
This is a script that sets up the database
</pre>

<pre>
install_flask.sh
This is a script that installs flask (if necessary).
</pre>

<pre>
webapp.sh
This is a script that runs the web app when used.
</pre>

<pre>
drop.sh
This is a script that drops the database 
</pre>

<pre>
README.md
This file is the best place to look for setup information and instructions
</pre>

The `src` folder contains the `SQL` and `web_app` folders
<pre>
SQL
This folder contains all of the related data for the database. 
It has a zipped folder called 'EXTRACT_ME' which will contain the setup scripts and all of 
the insertables
</pre>

<pre>
web_app
This folder contains necessary flask files such as 'app.py' and 'config.py' which are needed 
to run the GUI and they are also accompanied by necessary HTML documents and initializers
</pre>

## What is our database and why?

Our solar panel database is designed to help users make informed decisions about installing solar panels in their homes or businesses. To support this goal, we have developed a PostgreSQL database that tracks customer information, program details, and solar panel ownership and power generation. This database allows us to provide users with valuable insights into the costs and benefits of installing solar panels, including estimates of power generation, potential savings on energy bills, and information on available incentives and tax credits. By using the database, users can make data-driven decisions about whether solar panels are right for them and choose the best options for their needs and help them contribute to a more sustainable future.