## ShowerLLH project 

ShowerLLH is currently used in conjunction with V05-00-00 of the icerec software. For a general overview of how to install IceCube offline software, see the  [getting started guide](http://software.icecube.wisc.edu/offline_trunk/metaproject/quickstart.html). Assuming you have an icerec build, you must first add the ShowerLLH project to your icerec <code>src</code> directory. Once in your icerec directory, simply type:
```bash
cd src

git clone https://github.com/jrbourbeau/ShowerLLH.git
```

There should now be a <code>ShowerLLH</code> directory in your icerec <code>src</code> directory that contains the ShowerLLH project code. At this point, all the necessary code for the ShowerLLH project is in place and now must be compiled. To do this, we'll use cmake to make the necessary makefiles in our <code>build</code> directory and then compile.
 
```bash
cd ../build

$I3_PORTS/bin/cmake ../src

make ShowerLLH
```

## ShowerLLH scripts 

The scripts associated with ShowerLLH (used to build LLH tables, run on simulation/data, etc.) can be obtained via: 

```bash
git clone https://github.com/jrbourbeau/ShowerLLH_scripts.git
```

Go forth and use ShowerLLH!