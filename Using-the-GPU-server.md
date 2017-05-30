First, ssh to the machine (only possible via VPN or from HPI) 

`ssh place-recognizer-students@172.16.18.178`

You can change to a virtual environment using workon:

`workon env_adrian`

You can use my environment if you don't make any big changes, mxnet is already running there. If you want to create your own you can run

`mkvirtualenv my_new_env`

In your new environment you can install the version I installed mxnet (which seems to run fine) using

`pip install mxnet-cu80mkl`

And thats it. No need to build any weird libraries or anything, it works out of the boxes with computation on GPU. Remember that you must have access to GPU granted through LabShare though!