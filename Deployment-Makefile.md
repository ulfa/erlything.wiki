The following Makefile copies the tar to the raspberry pis

```Make
cperlything :
        $(MAKE) -C erlything cpall HOST=ronja USR=pi
        $(MAKE) -C erlything cpall HOST=erwin USR=pi
        $(MAKE) -C erlything cpall HOST=horst USR=pi
        $(MAKE) -C erlything cpall HOST=kiezkantine USR=pi
cptohorst :
         $(MAKE) -C erlything cpall HOST=horst USR=pi


```