**This is a Script to downsize Video files in a given folder**

I just got an FFmpeg.exe from online: [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html)
Created a folder and dropped the "Downsize Folder.bat" together with the "ffmpeg.exe" into it an run the Batch file.
It will ask what folder you want to downsize, and after any key, starts re-encoding file by file.

This script keeps all the original Video, Audio and Subtitle Tracks, just re-encodes it and lessens the quality. (this is the "CRF" parameter, 0 is best quality and 51 is worst: [Source URL](https://trac.ffmpeg.org/wiki/Encode/H.264))
Worked great to downsize the 1.7GB files of a large animated series .MKV files to 250/300MB a pop, without any noticeable visual loss of quality.
If applied to a Live Action show, you might want to lower the CRF value a bit.
