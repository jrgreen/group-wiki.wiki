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


- [Installing CUDA - Follow directions at this link](https://developer.nvidia.com/cuda-downloads)

     [After install, you will need to find the location of the cuda folder](https://stackoverflow.com/questions/9727688/how-to-get-the-cuda-version): 
     ```` 
     locate cuda | grep /cuda$     
     ````
     In my case, my cuda was installed at this folder
     ````     
     /usr/local/cuda-12.0/bin
     ````     
     Then I will need to change the environment variable PATH to point to that folder.
     ````
     nano ~/.bashrc (will open up an editor)
     Add these two export lines to bottom of the file:
     export PATH=/usr/local/cuda-12.0/bin${PATH:+:${PATH}}
     export LD_LIBRARY_PATH=/usr/local/cuda-12.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
     (Click Control O and Control X to exit the editor and return to command line)
     sudo reboot
     (While your computer is turning on get your PC into BIOs screen by clicking F2 or Del or F12 really fast and then follow Disabling Secure Boot isntructions below)
     nvcc --version (if it shows CUDA 12.0 or something like it, it worked)
     nvidia-smi (if it shows a table of your processor info it worked, otherwise try Reinstalling or see Versioning Issues)
     ````
- Uninstalling CUDA: You may want to uninstall/reinstall if you run into errors during the install.  Here is the code to do a complete uninstall:
     ````
     sudo apt-get --purge remove "*cublas*" "cuda*" "nsight*" 
     sudo apt-get --purge remove "*nvidia*"
     ````
     - If a reinstall did not work, you may want to disable secure boot.

- [Installing and Managing Multiple CUDA Versions](https://wiki.cs.umd.edu/gamma/view/Installing_multiple_versions_of_cuda_in_a_machine#:~:text=Installing%20multiple%20versions%20of%20cuda%20in%20a%20machine,version%2010.2.%20...%203%20Switching%20between%20the%20versions)
     - In case that page is no longer available here are the commands (if you are trying to install CUDA 11.7):
     - Select your desired version ( in my example I pick CUDA 11.7) from this [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive), so i chose Linux>>x86_64>>Ubuntu>>22.04>>runfile(local)>>Follow those commands remember the name of file
     - Assuming you picked CUDA 11.7 , and ran those commands,  now change in your ~/.bashrc file, to the version you just downloaded
     ````
     export PATH="/usr/local/cuda-11.7/bin:$PATH"
     export LD_LIBRARY_PATH="/usr/local/cuda-11.7/lib64:$LD_LIBRARY_PATH"
     ````
     - run 
     ````
     source ~/.bashrc
     ````
- Nvidia Driver Versioning Issues
     [If you encountered nvidia-smi error try following instructions from this link](https://www.murhabazi.com/install-nvidia-driver)
     ````
     sudo apt-get purge nvidia-*
     sudo apt-get update
     sudo apt-get autoremove
     apt search nvidia-driver
     sudo apt install libnvidia-common-470
     sudo apt install libnvidia-gl-470
     sudo apt install nvidia-driver-470
     nvidia-smi (should show your driver info instead of error)
     ````
* Disabling Secure Boot
    * Restart computer and while it is restarting keep clicking F2 or Del or f12 until it enters the BIOs screen
    * Find the Secure Boot Option and Disable it
    * If it is greyed out, and you cant change it, then go to Security and set your Admin and User Password, see if it is not greyed out.
    * If you still you cant click it, go to **Key Management** and **Delete PK**
    * If you still cant click it, you need to find out how to disable Secure Boot
    * Hit F10 and exit once you disabled Secure Boot 

- [Tools: CuPy](https://docs.cupy.dev/en/stable/user_guide/basic.html) Makes your numpy code faster if your computer has CUDA installed.
    - Try to install it in an existing conda environment first:
    ````
    conda install -c conda-forge cupy
    ````
    - If that does not work, create a new environment just for CuPy:
    ````
    conda create -n my_cupy_environment -c conda-forge numpy cupy     
    ````
    If you prefer just using Python no Anaconda, you need to 
    1. Identify your nvidia driver verrsion
    2. Install the Cupy version matching that driver version   
    ````
    nvidia-smi (to get your CUDA Version: 11.04 that was mine)
    pip install cupy-cuda11x
    ````
    - Then in a Python script you can use the power of GPU to do matrix computations (e.g. Matrix Multiplication)
    ````
    import cupy as cp
    A = cp.random.random((10000,10000))
    B = cp.random.random((10000,10000))
    #this block below is where we use GPUs
    with cp.cuda.Device(0): #use the first GPU you have
        C=A@B #perform matrix multiplication with your GPU   
    ````
- [Tools: Cunumeric/Legate](https://developer.nvidia.com/blog/accelerating-python-applications-with-cunumeric-and-legate/)
   -A library in Python that makes all the numpy functions work faster.<br>
   -Here are the exact commands I ran to get it to work:

	- In your terminal, create a new environment with any name you want (I called it simulations just replace that word with your desired new environment name) and include the packages numpy, legate and cunumeric:
        ````
        conda create -n simulations -c nvidia -c conda-forge -c legate numpy cunumeric
        ````

- [Tools: PyTorch is a Python library that runs matrix and tensor operations on GPUs.  A viable alternative for other Linear Algebra GPU libraries](https://pytorch.org/get-started/locally/#windows-verification)
    - Make sure you have Cuda Toolkit 11.7 installed
    - See the above tutorial for installing multiply Cuda Toolkit Versions
    - [Timing the PyTorch Performance](https://discuss.pytorch.org/t/how-to-measure-time-in-pytorch/26964/6)
    - [CUDA Events Help Time How fast PyTorch is](https://pytorch.org/docs/stable/generated/torch.cuda.Event.html)