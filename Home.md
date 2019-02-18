# UNIX date
`date --date='30 min ago' +'[%-m/%d/%y %H:%M'`
`Output`
`[1/30/19 09:41`

# UNIX grep and date
`grep --colour "$(date --date='30 min ago' +'\[%-m/%d/%y %H:%M')" SystemOut.log`

# UNIX egrep
`egrep --colour '2018-12-05 1[8-9].*Exception' consumermaster*.log -c`
`egrep --colour '1/30/19 .*Exception' consumermaster*.log -c`

# OODA
https://taylorpearson.me/ooda-loop/#The_OODA_Loop_Explained
