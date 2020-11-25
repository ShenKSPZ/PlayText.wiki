## English
First, add using at the front of your code:<br>
`using PlayTextSupport;`<br>
<br>
**Playing dialogue:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);`<br>
`[Graph]:DialogueGraph` means which dialogue graph you want to play. <br>
<br>
**Going to next dialogue:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);`<br>
`[Graph]:DialogueGraph` means which dialogue graph you want to play. This is same as playing dialogue. If the graph you gave is different from the dialogue playing right now, it will stop playing dialogue and start to play a new dialogue. <br>
`EventCenter.GetInstance().EventTriggered("PlayText.Next");`<br>
This is another way to go to the next dialogue. It will not take affect when there is no dialogue graph the PlayText is playing. <br>
<br>
**Changing PlayText language from code:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.ChangeLanguage", [Language]);`<br>
`[Language]:string` means which language you want to choose. The string must equal one of the languages that you define in the dialogue profile. This would only affect the next dialogue it will play. If you are playing a dialogue, this code will not affect the language of it. <br>
<br>
**Forcing dialogue to stop:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Stop");`<br>
<br>
**Moving highlight up:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionUp");`<br>
<br>
**Move highlight down:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionDown");`<br>
<br>
**Selecting an Option:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionSelect", [Index]);`<br>
`[Index]:int` means which Option you want to choose. <br>
<br>
**Highlighting an option:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionHover", [Index]);`<br>
`[Index]:int` means which Option you want to highlight. <br>
<br>
## 中文
首先，在代码头部添加一个using:<br>
`using PlayTextSupport;`<br>
<br>
**播放台词:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);`<br>
`[Graph]:DialogueGraph` 是您要播放的台词. <br>
<br>
**下一个台词:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Play", [Graph]);`<br>
`[Graph]:DialogueGraph` 是您要播放的台词。这段代码和播放台词是一样的。如果你给的台词文件和正在播放的不同，他会立刻停止正在播放的台词文件并播放新的台词。<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Next");`<br>
这是另一种播放下一个台词的方式，他不用传递台词文件，但是如果当前PlayText没有播放任何一个台词文件，这段代码将没有任何做用<br>
<br>
**改变语言:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.ChangeLanguage", [Language]);`<br>
`[Language]:string` 是您想要切换的语言. 该字符串必须等于你在Dialogue Profile中定义的语言的其中一个。这只会影响下一个播放的对话文件。如果您正在播放对话文件，则此代码不会影响其语言。<br>
<br>
**停止播放:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.Stop");`<br>
<br>
**向上移动选中的选项:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionUp");`<br>
<br>
**向下移动选中的选项:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionDown");`<br>
<br>
**选择某一个选项:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionSelect", [Index]);`<br>
`[Index]:int` 是你想要选择的选项的序号. <br>
<br>
**选中某一个选项:**<br>
`EventCenter.GetInstance().EventTriggered("PlayText.OptionHover", [Index]);`<br>
`[Index]:int` 是你想要选中的选项的序号. 选择意思是，直接选择某一个选项<br>