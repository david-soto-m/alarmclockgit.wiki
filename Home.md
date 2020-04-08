<h1>alarmclock</h1>
<p><h2>Synopsys</h2>alarmclock [OPTIONS]</p> 
<h2>Description</h2>
<p>This is an alarm clock sloppily implemented in C. It sounds the bell and reproduces an optional message after some time.</p>
	<h3>HH:MM,+HH:MM,+HHh,+MMm\n\t\tTime of alarm. Only considers the first one in the proper format. Default alarm goes off after five minutes.\n
	<h3>-h<h3>Shows this help and quits\n
	\tmsg\n\t\tMessage to show\n
	MORE\n\tTo make a stable recurring alarm with this program, use crontab -e. You may want to read man crontab first
	BUGS\n\tCurrently it does not deal well with +0[h,m]|+00:00 due to the way POSIX timers are implemented\n\tOther bugs are to be expected. If found mail info to davidsotomarchena@protonmail.com\n\n\n
