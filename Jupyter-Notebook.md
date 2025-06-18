How to run a jupyter notebook remotely on CAIR

Step 1. Do port forwarding. `ssh -L8880:login1.cair.mun.ca:22 username@garfield.cs.mun.ca`

Step 2. Connect to CAIR. `ssh login1.cair.mun.ca`

Step 3. Have a virtual environment with Jupyter installed. Refer to [this page](Python-Virtual-Environments).

Step 4. `jupyter-notebook --port=8880 .` This will start a jupyter notebook in the current directory on port 8880. (Note that the default port is 8888.) This will give you a link with the token of the form `http://localhost:8080/?token=234m239kj3j3m20`.

Step 5. Token thing.

Step 6. On your local machine, connect to localhost:8880 in a browser.