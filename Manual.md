<h1>alarmclock</h1>
<p><h2>Synopsys</h2>alarmclock [OPTIONS]</p> 
<h2>Description</h2>
<p>This is an alarm clock sloppily implemented in C. It sounds the bell and reproduces an optional message after some time.</p>
<h3>HH:MM,+HH:MM,+HHh,+MMm</h3>
<p>Time of alarm. Only considers the first one in the proper format. Default alarm goes off after five minutes.<p>
<h3>-h</h3><p>Shows help and quits.</p>
<h3>msg<h3><p>Message to show.</p>
<h2>More</h2> To make a stable recurring alarm with this program, you may use crontab -e. You may want to read man crontab first.
<h2>Bugs</h2>
* <p>Currently it does not deal well with +0[h,m]|+00:00 due to the way POSIX timers are implemented</p>
* <p>Other bugs are to be expected. If found mail info to davidsotomarchena@protonmail.com</p>
