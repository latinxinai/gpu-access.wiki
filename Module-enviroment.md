More info here 


[lmod](https://lmod.readthedocs.io/en/latest/)
[hpcwiki](https://hpc-wiki.info/hpc/Modules)


```bash
@server:~/$ module  avail

----------------- /usr/share/modules/modulefiles ------------------
anaconda  module-git   modules  python37-tf1.15  python37-torch07  
dot       module-info  null     python37-tf2     use.own  
```
Use `module load`  to lad a model and  `module unload` to unload  

```bash
@server:~$ module load <module_name>
```
Verify what modules do you use

```bash
@server-ia:~$ module list
```
to purge a  a module use
```bash
@server-ia:~$ module purge
```


```bash
$ module show R-4.1.0 
-------------------------------------------------------------------
/usr/share/modules/modulefiles/R-4.1.0:

module-whatis   Sets the environment for using R-4.1.0
prepend-path    PATH /shared/apps/R/4.1.0/bin
prepend-path    LD_LIBRARY_PATH /shared/apps/R/4.1.0/lib
-------------------------------------------------------------------
```


to know what python packages
```bash
python -m pip list

```
---


