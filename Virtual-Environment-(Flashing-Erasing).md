Enter Virtual Environment:
* Go to project folder
* Shift + Right Click => open command prompt
* Enter .\venv\Scripts\activate

Erase Flash in Virtual Environment:
* esptool --port COM4 erase_flash

Write Flash in Virtual Environment:
* esptool --port COM4 write_flash --flash_mode dio --flash_size detect 0x0 esp8266-20210202-v1.14.bin