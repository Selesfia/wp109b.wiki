# Fork
<p><a href="https://www.facebook.com/ccckmit/videos/10158962564926893/">Week12 Live</a></p>
<p><a href="https://www.w3schools.com/js/js_htmldom_methods.asp">HTML DOM method</a></p>
<p><a href="https://www.w3schools.com/js/js_htmldom_document.asp">HTML DOM document</a></p>
<p><a href="https://www.w3schools.com/js/js_htmldom_elements.asp">HTML DOM element</a></p>
<p><a href="https://www.w3schools.com/js/js_htmldom_html.asp">HTML DOM</a></p>




```
501 git pull origin master
502 ls
503 cd 01-hello/
504 ls
505 gcc fork1.c -o fork1
506 ls
507 ./fork1
508 ps
509 history
```

```
mac020:01-hello mac020$ gcc fork2.c -o fork2
mac020:01-hello mac020$ ./fork2
53252 : enter
53252 : after 1st fork
53252 : Hello world!
53254 : Hello world!
53253 : after 1st fork
mac020:01-hello mac020$ 53253 : Hello world!
53255 : Hello world!
```

```
mac020:01-hello mac020$ ./fork3&
[1] 53683
mac020:01-hello mac020$ 53683 : enter
53683 : after 1st fork
53683 : Hello world!
53684 : after 1st fork
53684 : Hello world!
53685 : Hello world!
53686 : Hello world!
mac020:01-hello mac020$ ps
PID TTY TIME CMD
52247 ttys000 0:00.03 /bin/bash -l
53683 ttys000 0:02.71 ./fork3
53684 ttys000 0:02.64 ./fork3
53685 ttys000 0:02.68 ./fork3
53686 ttys000 0:02.66 ./fork3
mac020:01-hello mac020$ ps
PID TTY TIME CMD
52247 ttys000 0:00.03 /bin/bash -l
53683 ttys000 0:37.98 ./fork3
53684 ttys000 0:38.17 ./fork3
53685 ttys000 0:37.87 ./fork3
53686 ttys000 0:37.99 ./fork3
mac020:01-hello mac020$ kill 53683
mac020:01-hello mac020$ ps
PID TTY TIME CMD
52247 ttys000 0:00.03 /bin/bash -l
53684 ttys000 0:49.89 ./fork3
53685 ttys000 0:49.57 ./fork3
53686 ttys000 0:49.49 ./fork3
[1]+ Terminated: 15 ./fork3
mac020:01-hello mac020$ kill 53684
mac020:01-hello mac020$ ps
PID TTY TIME CMD
52247 ttys000 0:00.03 /bin/bash -l
53685 ttys000 0:56.28 ./fork3
53686 ttys000 0:56.20 ./fork3
mac020:01-hello mac020$ kill 53685
mac020:01-hello mac020$ kill 53686
mac020:01-hello mac020$ ps
PID TTY TIME CMD
52247 ttys000 0:00.04 /bin/bash -l
```

```
mac020:02-child mac020$ gcc fork2.c -o fork2
mac020:02-child mac020$ ./fork2
54083: I am parent!
54085: I am child!
mac020:02-child mac020$ 54084: I am parent!
54086: I am child!
```

Source : github, facebook, w3schools