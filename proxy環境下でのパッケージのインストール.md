proxy設定をした上でpip install は出来なかったpip.iniの場所が不明  
proxy設定をした上でconda install は出来た

# conda のproxy設定
##proxyを調べる
cmdでpythonのコマンドラインを開く  
>>> import urllib.request  
>>> urllib.request.getproxies()  
を実行し，表示されたproxyをメモする.多分,httpsとhttpの２つが出てくる
