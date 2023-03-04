Information for new group members.

## Initial onboarding
All individuals conducting research in the group must have a valid UMB ID and an official research appointment with UMB.

Please contact Ryan Fitzgerald regarding the appointment process and related paperwork well ahead of your anticipated date of arrival.

Sign up for [UMB Alerts](https://www.umb.edu/preparedness/alert) to be notified about emergencies, campus closures, etc.

### Upon your arrival

Once your research appointment begins (official start date on the offer letter) you’ll need to get your picture taken and receive your ID card.
Information on getting a Beacon Card is [here](https://www.umb.edu/life_on_campus/beaconcard). Make sure you bring your driver’s license or passport with you to the ID office.

### Access to lab
Once you have a Beacon Card, email Ryan Fitzgerald <[Ryan.Fitzgerald@umb.edu](mailto:Ryan.Fitzgerald@umb.edu)> (please cc me) the following information:

- First and last name spelled correctly
- UMB ID number printed on the front of their Beacon Card
- Indicate whether: Undergraduate, Graduate, or Post Doc 
- Confirm whether: Lab safety training is completed yet 
- Requested access
- End date of access       (e.g., My two main dates are 8/31/XX and 12/31/XX)

If you are an international visitor, you should also plan on checking in with the International Student and Scholars Office (point of contact: Shaun Morgan <[Shaun.Morgan@umb.edu](mailto:Shaun.Morgan@umb.edu)>).

Contact me about access to the group email list (<[green-theory-group@googlegroups.com](mailto:green-theory-group@googlegroups.com)>), the group calendar, mattermost (for research communication), and Zotero.

## Information for postdoctoral researchers

The [Boston Postdoctoral Association](https://bostonpostdocs.org/) has useful information on housing, events, etc.

## HPC setup

- On campus, there are two [clusters](https://www.umb.edu/rc/hpc): chimera and gibbs
- The Massachusetts Green High-Performance Computing Center ([MGHPCC](https://www.mghpcc.org/)) is another resource
    - To get an account, fill out the application [form](http://wiki.umassrc.org/wiki/index.php/Main_Page)
    - Don't use the GHPCC as archival or backup storage
    - Email [It-rc@umb.edu](mailto:It-rc@umb.edu) for help with software/configuration
    - Copy Jason if there is a request that will need approval

The IT Research Computing group runs training sessions.

## Accessing your Lab Computer from Home
1. Download a package that lets you create a server on your lab computer
  ````
  sudo apt-get update
  sudo apt-get install openssh-server
  ````
2. Use the new package to create a server on your lab computer and [check that the server is running](https://devconnected.com/how-to-install-and-enable-ssh-server-on-ubuntu-20-04/)
  ````
  sudo systemctl status sshd
  ````
3. If the server is running, skip this step.  If it was not running [try **one** of the alternative commands to start server](https://www.cyberciti.biz/faq/howto-start-stop-ssh-server/):
  ````
  sudo systemctl start ssh
  sudo service ssh start
  sudo /etc/init.d/ssh start
  ````
4. Tell firewall to let people connect to your lab computer
  ````
  sudo ufw allow ssh
  ````
5. Get the IP Address of your Lab Computer
  ````
  hostname -I
  ````
6. On your home computer/laptop, enter the following command to connect to the IP Address of your lab computer ( I made up the one below 123.456.789.012)
  ````
  ssh 123.456.789.012
  ````

## Opening Jupyter Notebooks when You are Remotely Connecting to Your Lab PC from Home
1. Open a terminal/shell/command line and run the below command to start jupyter notebook on port 1234 (You can use this port, its not just an example)
  ````
  jupyter notebook --no-browser --port 1234
  ````
2. Open another terminal/shell/command line and type this
  ````
  ssh -N -f -L localhost:1234:localhost:1234 walter@158.121.122.173  #Replace the IP address with yours and also your username  
  ````
3. Go back to original terminal from step 1 and copy the link http://localhost:1234/? .... like in the picture below and paste in your browser
![image](https://user-images.githubusercontent.com/32148858/220961872-b7db3724-9b1d-4f0e-b85e-d356823349dd.png)
