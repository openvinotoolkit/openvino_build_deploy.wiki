# Windows 

Skip Steps 1 and 2 if you already installed Python3 and Git on Windows.

## 1. Install Python and Git

### 1.1 Install Python
> **NOTE:** ⚠️The version of Python that is available in the Microsoft Store is not recommended.⚠️ It may require installation of additional packages to work well with OpenVINO and the notebooks.

* Download a Python installer from python.org. Choose Python 3.9, 3.10 or 3.11 and make sure to pick a 64-bit version. For example, this 3.10.11 installer: 
https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe
* Double-click on the installer to run it, and follow the steps in the installer. **Check the box to add Python to your PATH**, and to install `py`. At the end of the installer, there is an option to disable the PATH length limit. It is recommended to click this.

### 1.1 Install Git 

* Download [GIT](https://git-scm.com/) from [this link](https://github.com/git-for-windows/git/releases/download/v2.45.1.windows.1/Git-2.45.1-64-bit.exe)
* Double click on the installer to run it, and follow the steps in the installer.

## 2. Install Drivers for GPU, and NPU (AI PC)

We recommend "Clean Install" of the WHQL Certified GPU driver to ensure the underlying libraries are correctly installed. 
https://www.intel.com/content/www/us/en/download/785597/834050/intel-arc-iris-xe-graphics-windows.html

Additionally, for AI PC users, please install the latest NPU driver (or last known working Intel® NPU Driver - Windows* 32.0.100.3053) to avoid any potential issues in compiling NPU kernels.
https://www.intel.com/content/www/us/en/download/794734/intel-npu-driver-windows.html

## 3. Install C++ Redistributable, FFMPEG(Optional)

* Download [Microsoft Visual C++ Redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe).
* Double click on the installer to run it, and follow the steps in the installer.

FFMPEG
* Download FFMPEG binary from here (https://ffmpeg.org/download.html)
* Set FFMPEG's path (e.g., C:\ffmpeg\bin) to the PATH environmental variable on Windows. 


## Troubleshooting
* Notebooks may have conflicting requirements (i.e., dependencies and versioning issues), and the best way to avoid such is to create a customer kernel for notebooks that have complex requirements. You can find how to create custom kernels for jupyter [here](https://doc.cocalc.com/howto/custom-jupyter-kernel.html). 

* If you have fbgemm.dll issue with optimum-cli, you can follow this thread on the potential fixes. [Failed to import pytorch fbgemm.dll or one of its dependencies is missing](https://discuss.pytorch.org/t/failed-to-import-pytorch-fbgemm-dll-or-one-of-its-dependencies-is-missing/201969)
* If you have installed multiple versions of Python, use `py -3.10` when creating your virtual environment to specify a supported version (in this case 3.10).

* If you use Anaconda, you may need to add OpenVINO to your Windows PATH. See the [wiki/Conda](https://github.com/openvinotoolkit/openvino_notebooks/wiki/Conda) page.

* If you see an error about needing to install C++, please either install [Microsoft Visual C++ Redistributable](https://visualstudio.microsoft.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2019) or use Python 3.7, which does not have this requirement.

* If you run into any dependencies issues or errors, we recommend reinstalling the entire virtual environment (i.e., delete the openvino_env folder and create a new one). Since packages are cached, it should not take very long to reset everything.  