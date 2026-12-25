## 题意
给定一电阻网络，电阻网络上有 $n$ 个节点，$m$ 个电阻连接着两个节点，给定 $k$ 个直接与电源正极连接的节点及其电压，$q$ 次询问任意两节点间的电压。

## 分析
求等效电路是不可能实现的，看到 $n\le200$ 想到可以对于每一个**节点**列方程跑高斯消元，在此之前现需要知道基尔霍夫电流定律，即**电路中任一个节点上，在任一时刻，流入节点的电流之和等于流出节点的电流之和**。写成表达式形式就是：

对于任意的节点 $\text{P}$，记电流流入 $\text{P}$ 的节点集合为 $\text{A}$，电流流出的节点集合为 $\text{B}$，即电流方向就是 $\text{A}$ 到 $\text{P}$ 到 $\text{B}$。

$$\sum_{k\in \text{A}}I_{k\to \text{P}}=\sum_{k\in \text{B}}I_{\text{P}\to k}$$

由欧姆定律可得：

$$\sum_{k\in \text{A}}\frac{U_{k\to \text{P}}}{R_{k\to \text{P}}}=\sum_{k\in \text{B}}\frac{U_{\text{P}\to k}}{R_{\text{P}\to k}}$$

现在我们遇到了问题，上述式子所包含的电压电流都是需要在边上处理的信息，而我们的时间复杂度只允许在点上处理，并且电流的方向也是无法确定的，因此需要将信息转化到点上，你想到了什么？

中学课本告诉我们：**电路中两节点间的电压即为两个节点的电势之差**。因此我们可以将上式化为：

$$\sum_{k\in \text{A}}\frac{\varphi_k-\varphi_{\text{P}}}{R_{k\to \text{P}}}=\sum_{k\in \text{B}}\frac{\varphi_{\text{P}}-\varphi_k}{R_{\text{P}\to k}}$$

其中 $\varphi_k$ 即为节点 $k$ 的电势，对上式移项：

$$\sum_{k\in \text{A}}\frac{\varphi_k-\varphi_{\text{P}}}{R_{k\to \text{P}}}+\sum_{k\in \text{B}}\frac{\varphi_k-\varphi_{\text{P}}}{R_{\text{P}\to k}}=0$$

$$\sum_{k\in \text{A}\cup\text{B}}\frac{\varphi_k-\varphi_{\text{P}}}{R_{k\to \text{P}}}=0$$

这时我们神奇的发现，信息不仅被转移到了点上，电流的方向也不需要判断了，因此我们将电阻 $R$ 看做常数，以 $\varphi$ 为主元列方程，考虑如何构造方程组：

若节点 $\text{P}$ 直接与电源正极相连，那么 $\text{P}$ 与电源负极之间的电压即为电势 $\varphi_{\text{P}}$，可直接得到，但为了方便还是将该等式视为一条方程。

其余的情况就可以利用上面的式子，将求和拆开：

$$\sum_{k\in \text{A}\cup\text{B}}\frac{\varphi_k-\varphi_{\text{P}}}{R_{k\to \text{P}}}=0$$

$$\sum_{k\in \text{A}\cup\text{B}}(\frac{1}{R_{k\to \text{P}}}\times\varphi_k)-\sum_{k\in \text{A}\cup\text{B}}(\frac{1}{R_{k\to \text{P}}}\times \varphi_{\text{P}})=0$$

即我们找了了一个关于节点 $\text{P}$ 和所有与 $\text{P}$ 相连的节点的电势的方程，由于每一个节点我们都可以得到一个这样的方程，因此可以将每一个节点的电势解出来，最后的询问任意两点间的电压即为两点间的电势作差。

## 代码

```cpp
#include<bits/stdc++.h>
#define INF 2e18
#define endl '\n'
#define pb push_back
#define fi first
#define se second
#define int long long
#define mem(x,v) memset(x,v,sizeof x)
using namespace std;
const int N = 205;
const double eps = 1e-6;

int n,m,k,q;
double start[N],voltage[N],matrix[N][N];
vector <pair<int,double> > g[N];

signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k>>q;
	for(int i=1,u;i<=k;i++)cin>>u,cin>>start[u];
	for(int i=1,u,v;i<=m;i++){
		double w;cin>>u>>v>>w;
		g[u].pb({v,w}),g[v].pb({u,w});
	}
	for(int i=1;i<=n;i++){
		double sum=0;
		if(fabs(start[i])>eps){
			matrix[i][i]=1,matrix[i][n+1]=start[i];
			continue;
		}
		for(auto it:g[i]){
			int v=it.fi,w=it.se;
			matrix[i][v]+=1.0/w,sum+=1.0/w;
		}
		matrix[i][i]=-sum;
	}
	for(int i=1;i<=n;i++){
		int r=i;
		for(int j=i+1;j<=n;j++)if(fabs(matrix[j][i])>fabs(matrix[r][i]))r=j;
		swap(matrix[i],matrix[r]);
		double div=matrix[i][i];
		for(int j=i;j<=n+1;j++)matrix[i][j]/=div;
		for(int j=i+1;j<=n;j++){
			div=matrix[j][i];
			for(int k=i;k<=n+1;k++)matrix[j][k]-=matrix[i][k]*div; 
		}
	}
	voltage[n]=matrix[n][n+1];
	for(int i=n-1;i>=1;i--){
		voltage[i]=matrix[i][n+1];
		for(int j=i+1;j<=n;j++)voltage[i]-=(matrix[i][j]*voltage[j]);
	}
	for(int i=1,u,v;i<=q;i++){
		cin>>u>>v,
		cout<<fixed<<setprecision(2)<<voltage[u]-voltage[v]<<endl;
	}
	return 0;
}
```
