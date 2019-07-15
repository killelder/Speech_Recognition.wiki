librosa各function解析  
### load  
```
y, sr = librosa.load(path, sr)
```
當sr=None時 sr=44100  
librosa預設是output float numpy array  
所以y是float  
要轉換成int 要乘 maxv = np.iinfo(np.int16).max 32767  