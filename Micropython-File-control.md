# 目錄操作
## import uos
* getcwd , uos.getcwd(),回傳目前路徑  ex. '/spiflash'

* ilistdir([path])
	```
	import uos
        a=uos.ilistdir()
	for x in a:
		print(x)
	```		
	```
	('main.py', 32768, 0, 34)
	('boot.py', 32768, 0, 104)
	('System Volume Information', 16384, 0, 0)
	('max7219_8digit.py', 32768, 0, 4531)
	('max7219_8digit_Count.py', 32768, 0, 1251)
	('max7219_8digit_Test.py', 32768, 0, 1318)
	('max7219.py', 32768, 0, 3615)
	('max7219_test.py', 32768, 0, 912)

	(file name , block size(byte),start,file size)
	```
			
* listdir([path]) , 如dir , 回傳一 List 只有檔名
	```
	uos.listdir()
	['main.py', 'boot.py', 'System Volume Information', 'max7219_8digit.py', 'max7219_8digit_Count.py', 'max7219_8digit_Test.py', 'max7219.py', 'max7219_test.py']

	```

* mkdir (path) ,創建一目錄
* chdir （path), 改變目前路徑
* rmdir (path) , 刪除子目錄
* rename （old file name, new file name)  , 檔案更名
* remove  (file name) ,刪除檔案
* sync() , 真正寫入 Flash

# 檔案讀寫
built-in open() function
```python
>>> f = open('data.txt', 'w')
>>> f.write('some data')
9
>>> f.close()
```
### 讀檔案

```
>>> f = open('data.txt')
>>> f.read()
'some data'
>>> f.close()
```
```
>>> f = open('data.txt')
>>> f.read()
'some data'
>>> f.close()
```
Note that the default mode when opening a file is to open it in read-only mode, and as a text file. Specify 'wb' as the second argument to open() to open for writing in binary mode, and 'rb' to open for reading in binary mode.

** r與r+區別：
r只讀，r+讀寫，不建立

w新建只寫，w+新建讀寫，二者都會將檔案內容清零

（以w方式開啟，不能讀出。w+可讀寫）

** w+與r+區別：

r+：可讀可寫，若檔案不存在，報錯；w+: 可讀可寫，若檔案不存在，建立

r+與a+區別：

