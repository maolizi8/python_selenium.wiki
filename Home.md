# APP自动化测试的一些记录

***

### 判断连接的手机设备
`
     def finddevices():
         rst = util.exccmd('adb devices')
         devices = re.findall(r'(.*?)\s+device',rst)
         if len(devices) > 1:
             deviceIds = devices[1:]
             logger.info('共找到%s个手机'%str(len(devices)-1))
             for i in deviceIds:            
                 logger.info('ID为%s'%i)
             return deviceIds
         else:
             logger.error('没有找到手机，请检查')
         return
`

***
