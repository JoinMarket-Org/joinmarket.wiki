JoinMarket - installation on Windows.
====================================

**Note**: This guide is for the current version; there will, probably very soon, be a significant simplification - some dependencies will be removed.

Some or all of this may or may not work for other versions of Windows. It is not claimed to be in any way comprehensive. Verification of downloads are your own responsibility.

0. Install JoinMarket - go to https://github.com/chris-belcher/joinmarket and click the "Download Zip" button on the right. Unzip it into any location you choose.

1. Install Python from https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi . Run the executable. Use the default choices; Python should then be installed in `C:\Python27`

2. Add Python to path via Control Panel -> System -> Advanced Settings -> Environment Variables. Go to the `PATH` variable and add:`;C:\Python27`
to the end of the string (don't forget the semi-colon).
Check Python runs. Open a new command prompt by typing `cmd.exe` into the Start menu. Type `python` and you should see something like:

    ```
    Python 2.7.8 (default....
    ....
    >>>
    ```
3. You need pip, a Python package installer. Download this: https://bootstrap.pypa.io/get-pip.py. Then run it with:

    ```
    python get-pip.py
    ```
It will install various exe files into `C:\Python27\Scripts`. You'll need to add this directory to your `PATH` variable, which you can do exactly as for `C:\Python27` as you did in (3). Note that for changes to take effect, you should restart your command prompt window. You should now have pip2.7.exe available on the command line.

4. You need the numpy package. Get the .whl file for numpy here: www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
Note, you want the cp27 version. When you have downloaded the whl file, run 

    ```
    pip2.7.exe install numpy‑1.9.2+mkl‑cp27‑none‑win32.whl
    ```
and this should complete the install of numpy.

5. Next, you need to install slowaes. Just run `pip2.7.exe install slowaes`

6. Next, you need to find install the dll for libnacl. First go to https://download.libsodium.org/libsodium/releases/ and choose the file libsodium-1.0.2-msvc.zip to download. Unzip anywhere, and then copy the file libsodium.dll from the directory <libsodium-extracted-dir>\Win32\Release\v120\dynamic, and paste it into root joinmarket directory (the same directory where yield-generator.py lives). Then you need to address the Visual C++ 2013 runtime dependency. Do so by going to www.microsoft.com/en-us/download/details.aspx?id=40784 and clicking Download. Choose x86. Once the runtime is installed you should be able to go to the joinmarket directory in your command prompt and type:
    python lib\enc_wrapper.py 
and get a success message.

7. Next, you need the Python module "socks". Go to sourceforge.net/projects/socksipy and download the zip.
Take the socks.py module (just that single file) and paste it into the directory `C:\Python27\Lib\site-packages` in your Python installation.

8. Finally it should work! You can try running the scripts `wallet-tool.py` and `yield-generator.py` and `send-payment.py`. Each has a help message to explain the syntax.