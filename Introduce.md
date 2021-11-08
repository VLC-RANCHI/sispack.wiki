SISPACK, **S**ee **I**n **S**ize **PACK**age is a CLI based program, where you can see the sizes of an installed program in a debian-based system.

You can install a package (.deb) and run it by a terminal. As shown:
<pre>
$ sispack
 0.00 Mb  sispack	
 0.01 Mb  default-jre	java-common
 0.01 Mb  lib32gcc1	gcc-10
 0.01 Mb  libncurses5-dev	ncurses
 0.01 Mb  ia32-libs	
 0.01 Mb  libobasis7.1-ooolinguistic	
 ...
 323.00 Mb  libgl1-mesa-dri	mesa
 572.94 Mb  linux-firmware	
-------------------------------
18769.5 MB ===> 18.3296 GB
-------------------------------
</pre>
This will show the total at the end in Megabytes and Gegabytes.
<pre>
$ sispack -h
Sispack version: 1.0
----------------------------------------------------
[ Options ]
    -f      :   find/search specific subject.
    -h      :   Help window | This page.
    -r      :   reverse the output.
    -a      :   See Author detail and more.
    
Example: [ sispack -f name_to_search ]
----------------------------------------------------</pre>
There are options. You can choose as needed.
      

&ensp;-f   :  It will find the file that you are requesting to filter.
&emsp;&ensp;[ Eg:  sispack -f \<filename\> ]

&ensp;-r   :  It will reverse the output by Des -> Asc . By default it is Asc -> Des.
&emsp;&emsp;*File searching is not available while reversing.

&ensp;-a  :  About and some more details.
