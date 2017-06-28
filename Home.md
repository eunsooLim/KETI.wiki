Welcome to the KETI wiki!


String 을 Dictionary로 바꾸기!! -> ast 라이브러리를 이용하면 됨!

import ast

examplestring='[{"metric":"test_daily_led","tags":{"factory_mart":"mart","MDS_ID":"00-360000233","led_inverter":"INVERTER","customer_id":"201602230014-1","holiday":"0","pan_pump":"pump","Device_Serial":"01220543054"},"aggregateTags":[],"dps":{"1477926000":0.027577778324484825,"1477929600":0.027577778324484825,"1477933200":0.027577778324484825,"1477936800":0.027577778324484825}}]'
exampledict= ast.literal_eval(examplestring)
print exampledict
print exampledict[0]['metric']
