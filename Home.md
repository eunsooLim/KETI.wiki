Welcome to the KETI wiki!


String 을 Dictionary로 바꾸기!! -> ast 라이브러리를 이용하면 됨!

import ast

examplestring='[{"metric":"test_daily_led","tags":{"factory_mart":"mart","MDS_ID":"00-360000233","led_inverter":"INVERTER","customer_id":"201602230014-1","holiday":"0","pan_pump":"pump","Device_Serial":"01220543054"},"aggregateTags":[],"dps":{"1477926000":0.027577778324484825,"1477929600":0.027577778324484825,"1477933200":0.027577778324484825,"1477936800":0.027577778324484825}}]'
exampledict= ast.literal_eval(examplestring)
print exampledict
print exampledict[0]['metric']

크론탭 사용법
https://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_%EB%B0%98%EB%B3%B5_%EC%98%88%EC%95%BD%EC%9E%91%EC%97%85_cron,_crond,_crontab

crontab -l 크론탭리스트보기
crontab -r 삭제(현재 사용자)

unixtime->datetime으로 변환

datetime.fromtimestamp(1488294000)


사용자 권한 주기
sudo adduser "아이디명"
sudo vim /etc/sudoers 
->w!로 저장하고, q!로 나가기!