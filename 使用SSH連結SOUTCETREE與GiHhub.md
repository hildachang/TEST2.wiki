## 一、 產生金鑰
1. 在sourceTree中點選 [Tools] -> [Create or Import SSH Keys] (會彈出PuTTY Key Generator視窗) -> [Generator]
![genkey](https://github.com/hildachang/TEST2/blob/master/temp/0530/genkey.PNG)
2. 在產生的過程中，需不停移動滑鼠 
![moveYourMouse](https://github.com/hildachang/TEST2/blob/master/temp/0530/moveYourMouse.PNG)

3. 金鑰產生完成後
* 設定與複製公鑰<br>
    key comment : 金鑰註解。<br>
    key passphrase : 私鑰密碼，非必填，日後開啟私鑰會用到，若有使用要記好密碼。<br>
    confirm passphrase: 確認密碼。<br>
    public key for pasting into OpenSSH authorized\_key file: 複製公鑰，先記於記事本內，待會會使用。
* 儲存公鑰與私鑰 :  [Save publie key] 、[Save priate key]
![key](https://github.com/hildachang/TEST2/blob/master/temp/0530/key.PNG) 

## 二、將金鑰加入 GitHub
1. 進入GitHub裡面的 [Settings] 

![Settings](https://github.com/hildachang/TEST2/blob/master/temp/0530/setting.PNG)

2. 選擇左側的 [SSH and GPG keys] -> 再點選右側的[New SSH Key] __
3. 輸入金鑰資訊: 於[Title] 中輸入該金鑰的Title， 於 [Key] 中貼上剛剛複製的公鑰  
![keyInform](https://github.com/hildachang/TEST2/blob/master/temp/0530/keyInform.PNG)

4. 輸入完後按下 [Add SSH key]，金鑰就會出現在列表中了 
![keylist](https://github.com/hildachang/TEST2/blob/master/temp/0530/keyList.PNG)


## 三、使用 GitHub 加入的金鑰連結 SourceTree
1. 在 GitHub 中，進入想要於 SourceTree 操作的 repository，找到 [Clone or download] 
![cloneOrDownload](https://github.com/hildachang/TEST2/blob/master/temp/0530/cloneOrDownload.PNG)

2. 選擇 [Use SSH] 後，複製連結 (開頭為git@github.com)  
![clonewithssh](https://github.com/hildachang/TEST2/blob/master/temp/0530/clonewithssh.PNG)

3. 設定本機電腦中的私鑰
* 在開始列找到一個電腦的小圖示 

![Pagent](https://github.com/hildachang/TEST2/blob/master/temp/0530/Pageant.png)
* 按下右鍵 [add key]，找到你的 private key 加入。 (若之前私鑰有設密碼，需輸入該密碼)
* 右鍵 [view keys]，可以檢視您所有的 private key  
![pageantkeylist](https://github.com/hildachang/TEST2/blob/master/temp/0530/pageantkeylist.PNG)

4. 開啟 sourceTree，[Clone] 功能，將剛剛複製的 SSH URL 貼上並決定路徑，按下 [clone]後設定即完成。 
![clone](https://github.com/hildachang/TEST2/blob/master/temp/0530/clone.PNG)![sucessfully](https://github.com/hildachang/TEST2/blob/master/temp/0530/successfully.PNG)


* 若要練習上傳檔案，可參考"[使用SOUTCETREE練習上傳檔案至GITHUB](https://github.com/hildachang/TEST2/wiki/%E4%BD%BF%E7%94%A8SOUTCETREE%E7%B7%B4%E7%BF%92%E4%B8%8A%E5%82%B3%E6%AA%94%E6%A1%88%E8%87%B3GITHUB)"

##### 參考網址
[代碼星球](http://codeplanet.me/archives/2014/11/sourcetree-connect-github-bitbucket-use-ssh-on-windows/) 