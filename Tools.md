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
- [Tools: CUDA (Official Linux Tutorial)](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)<br>
The official Linux tutorial is pretty long so I recorded the exact sequence of commands I ran on my workstation PC in order to get CUDA installed.
`<ol>

	<li><a href="https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_network">
	wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb<br>
	sudo dpkg -i cuda-keyring_1.0-1_all.deb<br>
	sudo apt-get update<br>
	sudo apt-get -y install cuda (This part will give you an error)
	</a></li>

	<li><a href="https://ubuntu.pkgs.org/22.04/cuda-amd64/libnvidia-gl-450_450.216.04-0ubuntu1_amd64.deb.html#howto">
	sudo apt-get update<br>
	sudo apt-get install libnvidia-gl-450 (this part will give you an error)
	</a></li>

	<li>sudo apt --fix-broken install</li>

	<li>sudo apt-get install libnvidia-gl-450</li>

	<li>sudo apt-get -y install cuda</li>
	
	<li>
	nvcc --version (if you see something about the CUDA Compiler, it means you installed it)
	</li>
</ol>`

If you have a Windows, you probably cannot follow those steps and will probably have to go to their [Official Windows Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html) or their Mac Installation guide which I cannot find.

- [Tools: Cunumeric/Legate](https://developer.nvidia.com/blog/accelerating-python-applications-with-cunumeric-and-legate/)<br>
   A library in Python that makes all the numpy functions work faster.<br>
   Here are the exact commands I ran to get it to work:
`<ol>
	<li>First you need to follow the steps above to isntall CUDA.</li>

	<li><a href="https://edu.itp.phys.ethz.ch/hs12/programming_techniques/openmpi.pdf#:~:text=Con%0Cgure%2C%20compile%20and%20install%20by%20executing%20the%20following,allcommand%20withmake%20-j4%20all%28this%20will%20compile%20using%204cores%29.">
	Install OpenMPI</a></li>

    <li><a href="https://doc.rust-lang.org/book/ch01-01-installation.html">Install Rust</a></li>

	<li>Run this: <a href="https://docs.nvidia.com/deeplearning/nccl/install-guide/index.html">sudo apt install libnccl2 libnccl-dev</a></li>

	<li><a href="https://developer.nvidia.com/blog/accelerating-python-applications-with-cunumeric-and-legate/">
	Follow all the steps in "Multinode installation and execution"
	</a></li>

</ol>`