## ShowerLLH project 

ShowerLLH is currently used in conjunction with V05-00-00 of the icerec meta-project. For a general overview of how to install IceCube offline software, see the  [getting started guide](http://software.icecube.wisc.edu/offline_trunk/metaproject/quickstart.html). If you have an icerec build, you can skip the next step in the installation. 

To install V05-00-00 of icerec, make an <code>icerec</code> directory where you would like to download the source code. This is typically done in your personal <code>/data/user/{username}</code> directory (e.g. <code>mkdir /data/user/{username}/icerec</code>). Once inside your <code>icerec</code> directory, type
```bash
svn co http://code.icecube.wisc.edu/svn/meta-projects/icerec/releases/V05-00-00/ src
```

You'll be asked to enter your code.icecube.wisc.edu account credentials and then the source code will be placed into a directory named <code>src</code> inside the <code>icerec</code> directory. 

Next, you must add the ShowerLLH project code to your icerec <code>src</code> directory. Once in your icerec directory, simply type:
```bash
cd src

git clone https://github.com/jrbourbeau/ShowerLLH.git
```

There should now be a <code>ShowerLLH</code> directory in your icerec <code>src</code> directory that contains the ShowerLLH project code. At this point, all the necessary code for the ShowerLLH project is in place and now must be compiled. To do this, we'll use cmake to make the necessary makefiles in our <code>build</code> directory and then compile.
 
```bash
mkdir ../build

cd ../build

$I3_PORTS/bin/cmake ../src

make ShowerLLH
```

## ShowerLLH scripts 

The scripts associated with ShowerLLH (used to build LLH tables, run the ShowerLLH grid search on simulation/data, etc.) can be obtained via: 

```bash
git clone https://github.com/jrbourbeau/ShowerLLH_scripts.git
```

The final step is to add the <code>ShowerLLH_scripts</code> directory to your <code>PYTHONPATH</code>. For example, you'll need something like 

```bash
export PYTHONPATH="/path/to/ShowerLLH_scripts:$PYTHONPATH"
```

in your .bash_profile, .zlogin, etc.

Go forth and use ShowerLLH!