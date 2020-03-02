When doing the pip -r install requirements.txt, FBSD users will most likely receive an error pertaining to unrarsrc not being able to build and failing on unrar-cffi installation (or not being able to locate a package). Thanks to @btxgit and @ryusaku for working thru this and testing it, this seems to be the work-thru:

1. Download the src file here: [most recent source of unrar-cffi](https://files.pythonhosted.org/packages/32/6b/5f6cffd8e30304d160933342214c097bb7dca9d52bd6cf14a1678b2ea0b9/unrar-cffi-0.1.0a5.tar.gz)

2. Install the gmake package so we can do the build: **pkg install gmake**
3. Unzip the src file somewhere and change (cd) into the directory
4. Edit _**buildconf.py**_ ---> change _**[getenv("MAKE", 'make')**_ ... ---> _**[getenv("MAKE", 'gmake')**_ ....
5. **python setup.py build**
6. **python setup.py install**

to test:
go into a command line python prompt:
**import unrar.cffi**
(if it comes back with an error, it's not installed. If it just goes to the next line, it's installed).