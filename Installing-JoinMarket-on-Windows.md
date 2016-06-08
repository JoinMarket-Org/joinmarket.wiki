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
Exit the Python console with `exit()` or by pressing Ctrl+C

3. **Optional** but desirable feature: libsecp256k1 support.

 You can install the libsecp256k1 binding on Windows, as long as you have Python and pip (see above) with `pip install secp256k1-transient` - note the "transient", this is different from the binding for Linux/OSX.

 After you've done so, you will probably need one more step. To check, try the command `python` and then `import secp256k1`. If you see no error message, you can proceed.

 In the likely case that you see an `Import Error: failed to load DLL`, this is because the libsecp256k1 binding for Windows depends on a libgcc dll shipped with MinGW. The name of the dll is `libgcc_s_dw2-1.dll`. You can solve the problem by simply getting a copy of that dll and putting it into your working joinmarket directory. I'd suggest installing MinGW itself from [here](https://sourceforge.net/projects/mingw/files/latest/download) or go to their website. There are some options here; this basic setup was reported working:

 From "Basic Setup":
  * mingw-developer-toolkit
  * mingw32-base
  * mingw32-gcc-g++
  * msys-base

 From "All Packages"
  * msys-crypt

 Once that is complete, you should have this dll in the folder `C:\MinGW\bin` (default location).

 Next, you can either make sure `C:\MinGW\bin` is added to your `PATH` variable, or you can simply copy `libgcc_s_dw2-1.dll` into your local joinmarket folder, as described for libsodium.

 Sanity check: start `python` at a command prompt (in your joinmarket folder, so the dll gets picked up, if you copied it there), and type:

    ```
    >>> import secp256k1
    >>>
    ```

 i.e. you should see no warning or error message. This will guarantee that Joinmarket picks up the libsecp256k1 binding, and so Joinmarket will no longer show a warning message about it on startup.

6. Next, you need to install the dll for libnacl. First go to https://download.libsodium.org/libsodium/releases/ and choose the file libsodium-1.0.3-msvc.zip to download. Unzip anywhere, and then copy the file libsodium.dll from the directory <libsodium-extracted-dir>\Win32\Release\v120\dynamic (do not use v140), and paste it into root joinmarket directory (the same directory where yield-generator.py lives). Then you need to address the Visual C++ 2013 runtime dependency. Do so by going to www.microsoft.com/en-us/download/details.aspx?id=40784 and clicking Download. Choose x86 even on a 64-bit system. Once the runtime is installed you should be able to go to the joinmarket directory (the main directory, which contains the file `wallet-tool.py` for example, not the subdirectory of that which is called `joinmarket`) in your command prompt and type:

    ```
    set PYTHONPATH=.
    python joinmarket\enc_wrapper.py 
    ```

 and get a success message.
 
8. Finally it should work! You can try running the scripts `wallet-tool.py` and `yield-generator-[basic, mixdepth,..].py` and `sendpayment.py`. Each has a help message to explain the syntax.

In case the Python installer won't add its paths to the environment variable PATH it could be done manually via Control Panel -> System -> Advanced Settings -> Environment Variables. Go to the  PATH  variable and add: `;C:\Python27;C:\Python27\Scripts` to the end of the string (don't forget the semi-colon).

## If you are using bitcoinqt or bitcoind and yield-generator

You will need to download curl from https://curl.haxx.se/download.html.

Once installed, configure the PATH as it was done just before so the directory containing cURL is in the list.

Then try to run cURL. (You need to create a new command line prompt for the change to the PATH variable be effective)

If you have an error which tell you a dll is missing then download and install the VC++ Redistributable for Visual Studio 2015 on https://www.microsoft.com/en-us/download/details.aspx?id=48145 for the corresponding cURL process architecture you downloaded. (x86 or x64)


