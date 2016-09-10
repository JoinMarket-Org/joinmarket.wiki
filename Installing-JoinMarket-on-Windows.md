JoinMarket - installation on Windows.
====================================

This guide describes how to install JoinMarket and its dependencies (python, libsodium, secp256k1) on Windows.

Some or all of this may or may not work for all versions of Windows. Reports appreciated. It is not claimed to be in any way comprehensive. Verification of downloads are your own responsibility.

0. Install JoinMarket - go to https://github.com/JoinMarket-Org/joinmarket/releases and download the most recent release. Unzip it into any location you choose.

1. Install Python from https://www.python.org/ftp/python/2.7.11/python-2.7.11.msi . Run the executable. Choose to install the feature **Add python.exe to Path** on local hard drive during installation; Python should then be installed in `C:\Python27` (EXTRA NOTE: the most recent 2.7 installation linked here seems to install pip automatically, which is very useful for step 4)

2. Check that Python runs. Open a new command prompt as administrator by typing `cmd.exe` into the Start menu and pressing Ctrl+Shift+Enter. Type `python` and you should see something like:

    ```
    Python 2.7.11 (default....
    ....
    >>>
    ```
Exit the Python console with `exit()` or by pressing Ctrl+C. Now, make sure your version of pip is up to date: run the command: `python -m pip install --upgrade pip`.

3. Install the libsecp256k1 binding.

 Refer to the [instructions](https://github.com/JoinMarket-Org/joinmarket/wiki/Installing-the-libsecp256k1-binding#installing-the-libsecp256k1-binding-on-windows).

6. Next, you need to install the dll for libnacl. First go to https://download.libsodium.org/libsodium/releases/ and choose the file libsodium-1.0.4-msvc.zip to download. Unzip anywhere, and then copy the file libsodium.dll from the directory <libsodium-extracted-dir>\Win32\Release\v120\dynamic (do not use v140), and paste it into root joinmarket directory (the same directory where yield-generator.py lives). Then you need to address the Visual C++ 2013 runtime dependency. Do so by going to www.microsoft.com/en-us/download/details.aspx?id=40784 and clicking Download. Choose x86 even on a 64-bit system, and run the executable.

 Note that after doing this, you must run `pip install -r requirements-windows.txt` and should not get an error message.
 
8. Finally it should work! You can try running the scripts `wallet-tool.py` and `yield-generator-[basic, mixdepth,..].py` and `sendpayment.py`. Each has a help message to explain the syntax.

In case the Python installer won't add its paths to the environment variable PATH it could be done manually via Control Panel -> System -> Advanced Settings -> Environment Variables. Go to the  PATH  variable and add: `;C:\Python27;C:\Python27\Scripts` to the end of the string (don't forget the semi-colon).

## If you are using bitcoinqt or bitcoind and yield-generator

You will need to download curl from https://curl.haxx.se/download.html.

Once installed, configure the PATH as it was done just before so the directory containing cURL is in the list.

Then try to run cURL. (You need to create a new command line prompt for the change to the PATH variable be effective)

If you have an error which tells you a dll is missing then download and install the VC++ Redistributable for Visual Studio 2015 on https://www.microsoft.com/en-us/download/details.aspx?id=48145 for the corresponding cURL process architecture you downloaded. (x86 or x64)


