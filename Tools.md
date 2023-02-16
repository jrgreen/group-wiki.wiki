- [Tools: Mattermost](https://mattermost.com/)
- [Tools: Zotero](https://www.zotero.org/)
- [Tools: Git](https://git-scm.com/)
- [Tools: GitHub](https://github.com/)
    - [Cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)
    - [A simple git workflow for writing papers](https://rvprasad.medium.com/a-git-workflow-for-writing-papers-in-latex-4cfb31be4b06)
- [Tools: Jupyter notebook](https://jupyter.org/)
    - [cite2c](https://github.com/takluyver/cite2c) - a package to include citations from Zotero directly in jupyter notebooks
- [Tools: Matplotlib color](https://www.w3schools.com/colors/colors_picker.asp)
- [Tools: Mathpix](https://mathpix.com/)
    - Convert images and PDFs to LaTeX, DOCX, Overleaf, Markdown, Excel, ChemDraw and more
    - Easily convert pictures of a whiteboard or notebook pages into LaTeX/Markdown
- [Tools: LanguageTool](https://languagetool.org/)
    - Grammar, style, and spell checker
- [Tools: UNIX Cheat Sheet](https://swcarpentry.github.io/shell-novice/)
- [Tools: APT](https://blog.packagecloud.io/apt-cheat-sheet/) The default package manager in UNIX
    - Install a package of a specific version: [sudo apt-cache madison <packagename>; sudo apt install package=version -V](https://itslinuxfoss.com/install-specific-version-package-using-apt/#:~:text=To%20install%20a%20specific%20version%2C%20the%20below-mentioned%20syntax,installer%20to%20retrieve%20that%20version%20of%20the%20package.)
- [Tools: CUDA (Official Linux Tutorial)](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)<br>
The official Linux tutorial is pretty long so I recorded the exact sequence of commands I ran on my workstation PC in order to get CUDA installed.


- [Downloading CUDA](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_local)
````
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin
sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/12.0.1/local_installers/cuda-repo-ubuntu2204-12-0-local_12.0.1-525.85.12-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2204-12-0-local_12.0.1-525.85.12-1_amd64.deb
sudo cp /var/cuda-repo-ubuntu2204-12-0-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda
nano ~/.bashrc (will open up an editor)
Add these two lines to bottom of the file:
export PATH=/usr/local/cuda-12.0/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-12.0/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
sudo reboot
nvcc --version (if it shows CUDA 12.0 or something like it, it worked)
nvidia-smi (if it shows a table of your processor info it worked)
````


- [Installing a Dependency libnvidia](https://ubuntu.pkgs.org/22.04/cuda-amd64/libnvidia-gl-450_450.216.04-0ubuntu1_amd64.deb.html#howto)
````
sudo apt-get update
sudo apt-get install libnvidia-gl-450 (this part will give you an error)
sudo apt --fix-broken install</li>
sudo apt-get install libnvidia-gl-450</li>
sudo apt-get -y install cuda</li>
nvcc --version (if you see something about the CUDA Compiler, it means you installed it)
nvidia-smi
````
        
         If you were unable to run nvidia-smi, try these commands to reinstall your nvidia driver:
        
        


````
        sudo apt-get remove --purge '^nvidia-.*'
        sudo apt-get install ubuntu-desktop
        sudo apt-get --purge remove "*cublas*" "cuda*"
        sudo apt-get --purge remove "*nvidia*"
        sudo add-apt-repository --remove ppa:graphics-drivers/ppa
        sudo rm /etc/X11/xorg.conf
        sudo apt autoremove
        sudo reboot
        Then you need to disable secure boot which is instructed below.
        sudo ubuntu-drivers devices
        sudo ubuntu-drivers autoinstall
        sudo reboot
````
If it is said something like:
````
The following packages have unmet dependencies:
 linux-modules-nvidia-525-5.19.0-32-generic : Depends: nvidia-kernel-common-525 (<= 525.78.01-1) but 525.85.12-0ubuntu1 is to be installed
````
It means that **nvidia-kernel-common-525** has many versions.  The computer wants the version **(<= 525.78.01-1)** but the current version you have
is **525.85.12-0ubuntu1**.
Go to this link [Ubuntu Nvidia Kernel Problem](https://askubuntu.com/questions/1436506/how-to-resolve-unmet-dependencies-error-when-upgrading-depends-nvidia-kernel-c)

* Disabling Secure Boot
    * Restart computer and while it is restarting keep clicking F2 or Del or f12 until it enters the BIOs screen
    * Find the Secure Boot Option and Disable it
    * If it is greyed out, and you cant change it, then go to Security and set your Admin and User Password, see if it is not greyed out.
    * If you still you cant click it, go to **Key Management** and **Delete PK**
    * If you still cant click it, you need to find out how to disable Secure Boot
    * Hit F10 and exit once you disabled Secure Boot 
- [Tools: Cunumeric/Legate](https://developer.nvidia.com/blog/accelerating-python-applications-with-cunumeric-and-legate/)<br>
   A library in Python that makes all the numpy functions work faster.<br>
   Here are the exact commands I ran to get it to work:
`<ol>
        <li><a href="https://github.com/nv-legate/cunumeric">The Cunumeric Repo Link</a></li>
	In your terminal, create a new environment with any name you want (I called it simulations just replace that word with your desired new environment name) and include the packages numpy, legate and cunumeric:
        ````
        conda create -n simulations -c nvidia -c conda-forge -c legate numpy cunumeric
        ````
	<li><a href="https://github.com/nv-legate/cunumeric/issues">Ask a Question on Cunumeric Issues Page</a></li>
        
</ol>`