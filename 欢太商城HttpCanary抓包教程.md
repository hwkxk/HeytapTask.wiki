### 首先自行在搜索引擎搜索 HttpCanary 下载安装（免费版即可，无需破解/付费）
#### 我们不需要抓详细的请求数据，只是抓取请求头，所以不需要安装SSL证书 测试安卓11都行
#### 1. 下载安装打开后，直接进入设置，目标应用 选择 欢太商城 步骤如图：
<center class="half">
   <img src="https://z3.ax1x.com/2021/08/04/fAOZKx.jpg" width="220"/>
   <img src="https://z3.ax1x.com/2021/08/04/fAjljI.jpg" width="220"/>
   <img src="https://z3.ax1x.com/2021/08/04/fAjtUS.jpg" width="220"/>
</center>

#### 2. HttpCanary设置完成后，先打开欢太商城APP，登录后，切换到首页，然后再切回HttpCanary点击开始抓包，按返回。
#### 返回到欢太商城，提示安全风险，请点击继续访问，然后在进入 领券中心， 此时注意观察抓包小窗
#### 看见有https://store.oppo.com 这个域名的请求即可停止，返回到HttpCanary抓包软件。
<center class="half">
   <img src="https://z3.ax1x.com/2021/08/04/fAj3ut.jpg" width="220"/>
   <img src="https://z3.ax1x.com/2021/08/04/fAj8DP.jpg" width="220"/>
</center>

#### 3. 回HttpCanary，随便点开一条https://store.oppo.com 的请求数据。
#### 右划切换到 请求 标签，往下滑就可以找到你本机的User-Agent和Cookie,长按即可复制数据到粘贴板

<center class="half">
   <img src="https://z3.ax1x.com/2021/08/04/fAjaCQ.jpg" width="200"/>
   <img src="https://z3.ax1x.com/2021/08/04/fEpLjJ.jpg" width="200"/>
   <img src="https://z3.ax1x.com/2021/08/04/fAjYE8.jpg" width="200"/>
</center>

#### 4. 把抓取的User-Agent和cookie,直接从粘贴板填入配置文件config.ini里面即可。
<img src="https://z3.ax1x.com/2021/07/20/WtPoa8.jpg">
