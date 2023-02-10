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
- [Tools: CUDA](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
CUDA makes your code faster by splitting up the tasks to different computers.
Here are instructions to set it up on a Linux PC with NVIDIA GPUs.
<ol>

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
	<a href=""></a>
	
	</li>
</ol>