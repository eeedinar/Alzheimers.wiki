# SSH to Discovery:
1. Open Terminal and run - <user-id> is the NUID <br /> 
`ssh <user-id>@login.discovery.neu.edu`

2. Allocate time for 24 hours - <br />
`srun --partition=short  --nodes=1 --ntasks=1 --cpus-per-task 1 --pty --export=ALL --mem=12G --time=24:00:00 /bin/bash`

3. Now, you can check that your job is running and note **NODELIST(REASON)** number ex. c0406 <br />
`squeue -u $USER`

4. GO to py36 conda virtual environment <br />
`conda activate py36`

5. Go to the directory where you have kept all the files for computation <br />
`cd Alzheimer/`

6. Run Jupyter lab at port **9087** <br />
`jupyter-lab --no-browser --ip=0.0.0.0 --port=9087`

7. Open a new Terminal and run : here **9087** (from step-6) is the port number and **c0406** (from step-3) is the compute node and leave it opened <br />
`ssh -L 9087:c0406:9087 <user-id>@login.discovery.neu.edu`

8. Go back to step-6 terminal and open the link shown in step-6 <br />
`http://127.0.0.1:9087/?token=630543dd2713df009815dd546830f33b8a156ecbb47b2f00`

Troubleshoot: <br />
Problem: "channel 3: open failed: connect failed: Connection refused" <br />
Solution: change port number in step-6 and step-7 and again run the link in step-6 generated from step-6 <br />

Problem : If Jupyter-lab connection dismisses
Solution: 
* Possibly your srun job is dismissed, go to the terminal --> do step-6 to step-8 again
* You may use less RAM to not get disconnected automatically