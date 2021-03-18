# English
First, add using at the front of your code:<br>
```C#
using PlayTextSupport;
```
### Playing dialogue graph file:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);
```
`[Graph]:DialogueGraph` means which dialogue graph you want to play. <br>

### Going to next node of current graph:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);
```
`[Graph]:DialogueGraph` means which dialogue graph you want to play. This is same as playing dialogue. If the graph you gave is different from the dialogue playing right now, it will stop playing dialogue and start to play a new dialogue. <br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Next");
```
This is another way to go to the next dialogue. It will not take affect when there is no dialogue graph the PlayText is playing. <br>

### Changing PlayText language from code:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.ChangeLanguage", [Language]);
```
`[Language]:string` means which language you want to choose. The string must equal one of the languages that you define in the dialogue profile. This would only affect the next dialogue it will play. If you are playing a dialogue, this code will not affect the language of it. <br>

### Forcing dialogue to stop:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Stop");
```

### Moving highlight up:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionUp");
```

### Move highlight down:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionDown");
```

### Selecting an Option:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionSelect", [Index]);
```
`[Index]:int` means which Option you want to choose. <br>
<br>
### Highlighting an option:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionHover", [Index]);
```
`[Index]:int` means which Option you want to highlight. <br>

# 中文
首先，在代码头部添加一个using:<br>
```C#
using PlayTextSupport;
```

### 播放台词:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);
```

`[Graph]:DialogueGraph` 是您要播放的台词. <br>

### 下一个台词:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);
```

`[Graph]:DialogueGraph` 是您要播放的台词。这段代码和播放台词是一样的。如果你给的台词文件和正在播放的不同，他会立刻停止正在播放的台词文件并播放新的台词。<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Next");
```

这是另一种播放下一个台词的方式，他不用传递台词文件，但是如果当前PlayText没有播放任何一个台词文件，这段代码将没有任何做用<br>

### 改变语言:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.ChangeLanguage", [Language]);
```

`[Language]:string` 是您想要切换的语言. 该字符串必须等于你在Dialogue Profile中定义的语言的其中一个。这只会影响下一个播放的对话文件。如果您正在播放对话文件，则此代码不会影响其语言。<br>

### 停止播放:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.Stop");
```

### 向上移动选中的选项:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionUp");
```

### 向下移动选中的选项:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionDown");
```

### 选择某一个选项:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionSelect", [Index]);
```
`[Index]:int` 是你想要选择的选项的序号。

### 选中某一个选项:<br>
```C#
EventCenter.GetInstance().EventTriggered("PlayText.OptionHover", [Index]);
```
`[Index]:int` 是你想要选中的选项的序号。选中的意思是，将某一个选项高亮。