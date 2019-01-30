# UNIX date
`date --date='30 min ago' +'[%-m/%d/%y %H:%M'`
`ese formato funciona y te da el mes de la forma 1,2,.. y no 01,02..`
`[1/30/19 09:41`
`claro, solo te muestra lo que paso en los ultimos 30 minutos`
`si quieres 1 hora, pues --date='1 hour ago'`

# UNIX grep and date
`grep --colour "$(date --date='30 min ago' +'\[%-m/%d/%y %H:%M')" SystemOut.log`

# UNIX egrep
`egrep --colour '2018-12-05 1[8-9].*Exception' consumermaster*.log -c`
`egrep --colour '1/30/19 .*Exception' consumermaster*.log -c`

