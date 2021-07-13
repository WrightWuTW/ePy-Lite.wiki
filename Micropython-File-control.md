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





