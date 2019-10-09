Welcome to the OpenDataZmassLab repository!

## Introduction
Here you will find code that can be used to analyze open data from the ATLAS experiment, with the concrete example of measuring the mass of the Z boson. The framework uses pyROOT through a Jupyter notebook and is meant to be packed up in a docker container so that everything can be done through a browser, no tricky local installations of ROOT etc needed. The repo is currently used for labs in courses in Modern Physics and Subatomic Physics at KTH Royal Institute of Technology in Stockholm, but can quite easily be generalized to fit any other situation where you want to give students easy access to ATLAS open data and quickly start making plots.

## Instructions for teachers

The lab exercises in the form of Jupyter notebooks are in [this OpenDataZmassLab repository](https://github.com/cohm/OpenDataZmassLab).

To make changes, clone the repo locally to your laptop and start the docker image with pyROOT and jupyter to get the environment and give it access to the path where you checked out the repo. When you open the jupyter notebook in a browser (make sure to adjust the port number if needed) you can access the files in that directory on your local disk and edit (and test) them through the jupyter interface. Save the changes, commit and push to github outside of docker and the jupyter interface.

Here's an example of how to get this set up:

```
cd /Users/cohm/Desktop/tmp/
git clone https://github.com/cohm/OpenDataZmassLab.git
docker run -v /Users/cohm/Desktop/tmp/OpenDataZmassLab:/work -p 3000:8080 cohm/pyroot-notebook
```

Now `OpenDataZmassLab` should show up as a directory in the jupyter interface.

### Play With Docker

Labben använder jupyter notebooks som körs via Docker.
Docker finns tillgängligt för alla med ett Docker-konto (gratis) i 4-timmars-sessioner på http://play-with-docker.com/. 
På denna sida har man tillgång till en Virtual Machine som har Docker.
Man kan också installera Docker själv, via https://www.docker.com/get-started.