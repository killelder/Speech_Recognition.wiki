librosa各function解析  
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