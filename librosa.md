主要是因為傳統的FFT, 會完全把時域空間轉換為頻域空間  
會完全失去時域的變化  
所以採用STFT, 對一部分的時間做FFT  
這樣就可以產生對不同時間點的FFT  
![DFT of each piece](http://latex.codecogs.com/gif.latex?x[m;k]=\sum_{n=0}^{L-1}x[m+n]e^{-j\frac{2\pi}{L}nk})  
x是stft轉換後的data, m開始點到k點結束(窗長度L)  
如果要把stft轉換成spectrogram(頻率強度 vs 時間)  
* color magnitude  
* use ![](http://latex.codecogs.com/gif.latex?10log_{10}(\left\|x[m;k]\right\|))會比較好(power in dBs)  
* plot spectral slices one after another  
  
如果我們已知system clock ![](http://latex.codecogs.com/gif.latex?F_{s}), 我們可以標註the axis  
* highest positive frequency: ![](http://latex.codecogs.com/gif.latex?F_{s}/2) HZ  
* frequency resolution: ![](http://latex.codecogs.com/gif.latex?F_{s}/L) HZ (所以L越大frequency resolution越好)  
* width of time slices: ![](http://latex.codecogs.com/gif.latex?LT_{s}) seconds (T是週期)  
  
* time resolution : ![](http://latex.codecogs.com/gif.latex?{\Delta}t=L)
* frequency resolution : ![](http://latex.codecogs.com/gif.latex?{\Delta}f={2\pi}/L)  
* ![](http://latex.codecogs.com/gif.latex?{\Delta}t{\Delta}f={2\pi})  
  
可以參考這影片[STFT](https://www.youtube.com/watch?v=g1_wcbGUcDY)  
或是比較hardcore一點的[STFT公式](https://www.youtube.com/watch?v=RvKyTCx04u4)  
  
窗函數解釋  
[python 窗函數](http://blog.lisp4fun.com/2018/05/17/window)  
  
-------------------------------------
#librosa各function解析  
### load  
讀取音頻的時間空間訊號
```
y, sr = librosa.load(path, sr)
```
當sr=None時 sr=44100 (sr是採樣率)  
y 是float numpy array  
音訊bit solution有分8bits, 16bits(代表存一個取樣點所給的bits數)  
y就是normalize過的signal amplitude  
所以如果要把y轉換成int array要乘上 32767(16bits)  
    
### time_to_frames  
把時序空間轉換成STFT frames  
```
librosa.time_to_frames([0,1,2], sr=sr)
```
default hop_length = 512
會把[0,1,2] 時間轉化成 t*sr/hop_length  
  
### stft  
把時序空間的data轉換成頻率空間  
```
y, sr = librosa.load(path, sr)
yf = librosa.stft(y) 
```
原本應該使用傅立葉轉換來做頻域分析, 但這樣一來就會完全失去對時間的變化  
所以STFT採用窗函數對特定時間進行傅立葉轉換, 對固定的hop_length內取窗函數  
即可得到在該時間點的頻譜分析  
窗越小, 時域解析度好, 但頻域解析度差  
窗越大, 時域解析度差, 但頻域解析度好  
預設是hann 窗函數, 可以參考wiki的解說[wiki hann窗函數](https://zh.wikipedia.org/wiki/%E7%AA%97%E5%87%BD%E6%95%B0#Hann%E7%AA%97)  
window_size 是取幾個採樣點, 預設2048, 是由4個hop_length組成  
因為窗函數都是對稱結構, w(-t) = w(t)  
轉出來的頻域空間會是1025的shape, 1024是2048/2, 多出來的1應該是0  
轉出來的時域空間是total time 採樣點/512, 假設有102400個音訊點 ==> 102400/512  

