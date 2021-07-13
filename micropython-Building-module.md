# Python standard libraries and micro-libraries
## gc , ram 回收

## array

## ubinascii
	* a2b_base64      
	* b2a_base64      
	* hexlify
	* unhexlify

## utime
	localtime
	mktime          
	sleep
	sleep_ms        
	sleep_us        
	ticks_add       
	ticks_cpu
	ticks_diff      
	ticks_ms        
	ticks_us        
	time

## _thread
	LockType        
	allocate_lock   
	exit
	get_ident       
	stack_size      
	start_new_thread

## framebuf Class

### FrameBuffer function
	FrameBuffer.fill(c)
	FrameBuffer.pixel(x, y[, c])
	FrameBuffer.hline(x, y, w, c)
	FrameBuffer.vline(x, y, h, c)
	FrameBuffer.line(x1, y1, x2, y2, c)
	FrameBuffer.rect(x, y, w, h, c)
	FrameBuffer.fill_rect(x, y, w, h, c)
	FrameBuffer.text(s, x, y[, c])
	FrameBuffer.scroll(xstep, ystep)
	FrameBuffer.blit(fbuf, x, y[, key])
	FrameBuffer1 

### Constants   
	framebuf.MONO_VLSB :Monochrome (1-bit) color format This defines a mapping where the bits in a byte are vertically mapped with bit 0 being nearest the top of the screen
	framebuf.MONO_HLSB :Monochrome (1-bit) color format,Each byte occupies 8 horizontal pixels with bit 7 being the leftmost
	framebuf.MONO_HMSB :Monochrome (1-bit) color format ,Each byte occupies 8 horizontal pixels with bit 0 being the leftmost
	framebuf.RGB565 :Red Green Blue (16-bit, 5+6+5) color format
	framebuf.GS2_HMSB :Grayscale (2-bit) color format
	framebuf.GS4_HMSB :Grayscale (4-bit) color format
	framebuf.GS8 :Grayscale (8-bit) color format
	framebuf.MVLSB            



