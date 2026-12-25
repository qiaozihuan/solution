# P4923 题解

典典状压 dp 题，其实蓝到绿差不多。

## 吐槽

感觉这个题意描述和读入格式很雷霆啊，建议先多读几遍。

~~gcd 小时候在游戏里迷路了，想回家不得不穿过血流成河的次元，电流涌动的次元，震颤不止的次元和剧毒沸腾的次元~~

## 思路

可以发现此题要做的事情其实就是一个 TSP（旅行商）问题的改版。

[什么是旅行商问题1](https://blog.csdn.net/bjweimengshu/article/details/100074636)

[什么是旅行商问题2](https://baike.baidu.com/item/%E6%97%85%E8%A1%8C%E5%95%86%E9%97%AE%E9%A2%98)

对于没有传送的情况，做法即为对于每个状态尝试加入一个为获取的宝物，状态中记录获取到宝物的集合和当前位置是第几个宝物。

我们发现这个传送机制不好处理，但是最多只有 $8+4=12$ 次传送，考虑分层图，传送即为前往下一层。

设 $f_{S,i,j}$ 表示收集了 $S$ 中的宝物，当前使用了 $i$ 次传送，当前位置为宝物 $j$ 的最短时间，$g_S$ 表示收集集合 $S$ 的宝物后可以获得多少免费传送次数，$dis_{i,j}$ 表示 $i$ 到 $j$ 的路径，那么转移如下：

$$
\begin{cases}
f_{S,i,j}+dis_{j,l}\to f_{S\cup l,i,l} & l\notin S\\
f_{S,i,j}\to f_{S\cup l,i+1,l} & l\notin S,i\neq k+g_S\\
\end{cases}
$$

可以将起点设为 $0$ 号宝物，初始化设 $dp_{\varnothing,0,0}=0$，其余值为 无穷大。

最后答案即为 $\min\limits^{k+g_{\mathbb U}}_{i=1} \min\limits^{m}_{j=1} f_{\mathbb U,i,j}$，总时间复杂度 $O(2^k\sum\limits^{s}_{i=1}a_ik^2)$。

## Code

少数变量名和~~幽默的~~原题面有出入。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,t,k,s,m,x,y,z,a[10],p[15],dis[205][205],g[5000],h[15],f[5000][15][15],ans;
vector <int> e[10];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> t >> k >> s ;
	for(int i=1;i<=s;i++){
		cin >> x ;
		while(x--) cin >> y ,e[i].push_back(y);
	}for(int i=1;i<=s;i++) cin >> a[i] ;
	for(int i=1;i<=t;i++) cin >> p[i] ;
	cin >> m ;
	memset(dis,0x3f,sizeof(dis));
	memset(f,0x3f,sizeof(f));
	for(int i=1;i<=n;i++) dis[i][i]=0;
	for(int i=1;i<=m;i++){
		cin >> x >> y >> z ;
		dis[x][y]=min(dis[x][y],z);
		dis[y][x]=min(dis[y][x],z);
	}for(int k=1;k<=n;k++) for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
	for(int i=1;i<=t;i++){
		cin >> x ;
		for(int j=1;j<=x;j++) cin >> y ,h[i]+=(1 << (y-1));
	}cin >> p[0] ;
	ans=f[0][0][0],f[0][0][0]=0;
	for(int i=1;i<=s;i++){
		int tmp=0;
		for(int j:e[i]) tmp+=(1 << (j-1));
		for(int s=tmp;s<(1 << t);s=((s+1) | tmp)) g[s]+=a[i];
	}for(int s=0;s<(1 << t);s++){
		for(int i=0;i<=k+g[s];i++){
			for(int j=0;j<=t;j++){
				for(int l=1;l<=t;l++){
					if(((s >> (l-1)) & 1) || ((s | h[l])!=s)) continue;
					f[s | (1 << (l-1))][i][l]=min(f[s | (1 << (l-1))][i][l],f[s][i][j]+dis[p[j]][p[l]]);
					if(i!=k+g[s]) f[s | (1 << (l-1))][i+1][l]=min(f[s | (1 << (l-1))][i+1][l],f[s][i][j]);
				}
			}
		}
	}for(int i=0;i<=k+g[(1 << t)-1];i++) for(int j=0;j<=t;j++) ans=min(ans,f[(1 << t)-1][i][j]);
	cout << ans ;
	return 0;
}
```

感谢阅读。
