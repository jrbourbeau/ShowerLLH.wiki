## ShowerLLH project 

ShowerLLH is currently used in conjunction with V04-08-00 of the icerec software. We are working on modifying ShowerLLH to be compatible with the most up-to-date version of icerec. For a general overview of how to install IceCube offline software, see the  [getting started guide](http://software.icecube.wisc.edu/offline_trunk/metaproject/quickstart.html). Assuming you have icerec installed, you must first add the ShowerLLH project to your icerec <code>src</code> directory. This can be done via git or subversion. 

For git users, simply type:
```bash
cd src

git clone https://github.com/jrbourbeau/ShowerLLH.git
```

Subversion users should type: 
```bash
cd src

svn co http://code.icecube.wisc.edu/svn/sandbox/fmcnally/ShowerLLH/ ShowerLLH
```

There should now be a <code>ShowerLLH</code> directory in your icerec <code>src</code> directory that contains the ShowerLLH project code. ShowerLLH also has a dependency on an un-official astro project (not to be confused with the astro project present in more recent versions of icerec), which is not included in icerec. This project must also be manually added to your icerec <code>src</code> directory. 

```bash
svn co http://code.icecube.wisc.edu/svn/sandbox/fmcnally/astro/ astro
```

At this point, all the necessary code for the ShowerLLH project is in place and now must be compiled. To do this, we'll use cmake to make the necessary makefiles in our <code>build</code> directory and then compile.
 
```bash
cd ../build

$I3_PORTS/bin/cmake ../src

make
```

## ShowerLLH scripts 

The scripts associated with ShowerLLH (used to build LLH tables, run on simulation/data, etc.) can be obtained via: 

```bash
git clone https://github.com/jrbourbeau/ShowerLLH_scripts.git
```

Go forth and use ShowerLLH!