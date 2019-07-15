librosa各function解析  
### load  
```
y, sr = librosa.load(path, sr)
```
load出來的data是時間空間  
當sr=None時 sr=44100 (sr是採樣率)  
y 是float numpy array  
要轉換成int 要乘 maxv = np.iinfo(np.int16).max 32767  
  
### time_to_frames  
