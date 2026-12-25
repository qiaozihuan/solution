看到无公共点路径，想到 [LGV 引理](https://oi-wiki.org/graph/lgv/)。

:::info[LGV 引理]
在 DAG 中指定 $n$ 个起点 $s_i$ 和 $n$ 个终点 $t_i$。

定义 $n\times n$ 矩阵 $M_{i,j}$ 为 $s_i$ 到 $t_j$ 边权乘积之和。当边权为 $1$ 时即路径条数。

定义满足任意两条路径无公共点的一组路径 $S$ 有两个属性：排列 $\sigma(S)$ 表示从 $s_i$ 出发的路径连向 $t_{\sigma(S)_i}$。$w(S)$ 表示 $S$ 所有路径的边权乘积之积。

定义一个排列 $\pi$ 的逆序对为 $I(\pi)$，则有 $M$ 的行列式 $\det M=\sum_S(-1)^{I(\sigma(S))}w(S)$。即逆序对为偶数的路径组边权乘积减去逆序对为奇数的。同样的，当边权为 $1$ 时即路径条数。
:::

不难发现本题符合 LGV 引理的特征，除了本题是**交点数**为偶数的减去**交点数为奇数的**。

事实上，交点数的奇偶性与逆序对数的奇偶性相同：一条路径不可能跨过中间的路径不相交，而去和不相邻路径相交，因此交点的实质是**交换两条相邻的路径**。又因为交换相邻元素，逆序对加或减 $1$，奇偶性总改变，因此交点数的奇偶性与逆序对数的奇偶性**相同**。

于是发现这玩意可以直接用 LGV 做：边权全为 $1$，建矩阵要求任意起点和终点之间的路径方案数，可用拓扑排序，求行列式可用高斯消元。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=500005,M=105,mod=998244353;
int t,n,m,mat[M][M],det=1,p[N],q[N],id[N],f[N],sum[N],cnt;
vector<int>g[N];
inline int fp(int x,int y){ // 快速幂
	x%=mod;
	int r=1;
	while(y){
		if(y&1)r=r*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return r;
}
inline void mul(int x,int y){ // 第 x 行乘 y，行列式乘 y，要求原矩阵行列式就要反过来除以 y
	(det*=fp(y,mod-2))%=mod;
	for(int i=1;i<=m;i++)(mat[x][i]*=y)%=mod;
}
inline void addmul(int x,int y,int z){ // 第 y 行加上第 x 行乘 z，行列式不变
	for(int i=1;i<=m;i++)(mat[y][i]+=mat[x][i]*z%mod)%=mod;
}
inline void Swap(int x,int y){ // 交换第 x 和 y 行，行列式取反
	(det*=mod-1)%=mod;
	for(int i=1;i<=m;i++)swap(mat[y][i],mat[x][i]);
}
inline int hls(){ // 高斯消元求行列式
	for(int i=1;i<=m;i++){
		bool f=0;
		for(int j=i;j<=m;j++){
			if(mat[j][i]){
				f=1;
				if(j!=i)Swap(i,j);
				break;
			}
		}
		if(!f)return 0;
		mul(i,fp(mat[i][i],mod-2));
		for(int j=i+1;j<=m;j++)addmul(i,j,(mod-mat[j][i])%mod);
	}
	for(int i=m-1;i>=1;i--){
		for(int j=i+1;j<=m;j++){
			addmul(j,i,(mod-mat[i][j])%mod);
		}
	}
	return det; 
}
inline int node(int x,int y){ // 求第 x 行第 y 个节点的编号
	return sum[x-1]+y;
}
inline void tp(int x){ // 以 x 为起点做拓扑排序
	queue<int>q;
	for(int i=1;i<=cnt;i++){
		for(auto j:g[i]){
			++id[j];
		}
	}
	for(int i=1;i<=cnt;i++){
		f[i]=(x==i);
		if(!id[i])q.push(i);
	}
	while(!q.empty()){
		int top=q.front();
		q.pop();
		for(auto i:g[top]){
			--id[i];
			(f[i]+=f[top])%=mod;
			if(!id[i]){
				q.push(i);
			}
		}
	}
}
inline void input(){ // 烦琐的输入过程
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>m;
		p[i]=m;
		sum[i]=sum[i-1]+m;
	}
	for(int i=2;i<=n;i++){
		int z;
		cin>>z;
		q[i]=z;
	}
	for(int i=2;i<=n;i++){
		while(q[i]--){
			int u,v;
			cin>>u>>v;
			g[node(i-1,u)].push_back(node(i,v));
		}
	}
	cnt=sum[n];
}
inline void solve(){
	input();
	det=1;
	for(int i=1;i<=m;i++){ // 建矩阵
		tp(i); // 拓扑
		for(int j=1;j<=m;j++){
			mat[i][j]=f[node(n,j)];
		}
	}
	cout<<hls()<<'\n';
	for(int i=1;i<=cnt;i++)g[i].clear(); // 多测清空 vector
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--)solve();
	return 0;
}
```
:::
