不是哥们，这有紫？我都能场切！

这个概率不知道何意味，概率乘总方案数等于合法方案数。发现是数数题。

发现我不会刻画不联通咋办？考虑反难则正，直接做。

可以看出，合法（联通）的方案只有以下三种：
1. 一个点连出去两条边，再分别连出去各一条边。
2. 一个点连出去三条边，再选一个连出去一条边。
3. 一个点连出去四条边。

首先，可以把第 $3$ 种的贡献算出来，就是 $\sum\limits_{i=1}^n{deg_i\choose4}$。

接下来算情况 $2$ 的贡献，即为 $\sum\limits_{i=1}^n{deg_i-1\choose2}\cdot\sum\limits_{j\in N_i}(deg_j-1)$，其中，$N_i$ 为 $i$ 的邻域，至于为什么要减 $1$，其实就是要把 $(i,j)$ 这条边扣掉。

然后是情况 $1$，令 $c_i=\sum\limits_{j=N_i}(deg_j-1)$，则答案为 $\sum\limits_{i=1}^n{c_i\choose2}$。

但是我们发现，答案会重复。考虑减掉就是了。

以下是几种会算重或根本就不能算的。
### 三元环
![](https://cdn.luogu.com.cn/upload/image_hosting/vrgje7f0.webp)

每一个三元环会在情况 $1$ 里面算 $3$ 次（$x,y,z$ 三个顶点各 $1$ 次），都要减掉。这一部分贡献为 $-3\times$ 三元环个数。
### 三个分叉
![](https://cdn.luogu.com.cn/upload/image_hosting/94u9kc3w.webp)

这个会在情况 $1$ 中被 $y,z,w$ 三个点都算一次，均需减去。贡献为 $-3\times\sum\limits_{i=1}^n{deg_i\choose3}$。
### 三元环连一条边
![](https://cdn.luogu.com.cn/upload/image_hosting/kixwuacu.webp)

这样的东西会被情况 $1$ 的顶点 $y,z$ 各算一次，被情况 $2$ 的 $(x,y)$ 和 $(x,z)$ 也各算一次。这一部分的贡献为 $-3\times\sum\limits_{\text{3-cycle}(x,y,z)}(deg_x-2+deg_y-2+deg_z-2)$。
### 四元环
![](https://cdn.luogu.com.cn/upload/image_hosting/lgedmj9u.webp)

每一个四元环会在情况 $1$ 中每个顶点算一次。这一部分的贡献为 $-3\times$ 四元环个数。

因此，使用三元环、四元环计数板子即可。

参考代码：
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
#ifdef ONLINE_JUDGE
#define debug(x)
#define debugv(x)
#else
#define debug(x) cout<<#x<<':'<<x<<'\n';
#define debugv(x) cout<<#x<<':'<<x.size();for(int i:x)cout<<' '<<i;cout<<'\n';
#endif
const int N=2e5+5,M=1e9+7,inv2=(M+1)/2;
int qp(int a,int b){int s=1;while(b){if(b&1)s=s*a%M;a=a*a%M,b>>=1;}return s;}
const int inv6=qp(6,M-2),inv24=qp(24,M-2);
int n,m,ans,deg[N],cnt[N];
vector<int>g[2][N],e[N];
int vis[N];
int id[N];
int c[N];
int C(int n,int m){
	n%=M;
	if(m==4)return n*(n-1)%M*(n-2)%M*(n-3)%M*inv24%M;
	if(m==3)return n*(n-1)%M*(n-2)%M*inv6%M;
	return n*(n-1)%M*inv2%M;
}
void work(){
	ans=0;
	cin>>n>>m;
	for(int i=1;i<=n;i++)g[0][i].clear(),g[1][i].clear(),e[i].clear(),vis[i]=deg[i]=0;
	vector<array<int,2>>edg;
	while(m--){
		int x,y;cin>>x>>y;
		edg.push_back({x,y});
		g[0][x].push_back(y),g[0][y].push_back(x);
		++deg[x],++deg[y];
	}
	for(int i=1;i<=n;i++)for(int j:g[0][i])if(deg[i]>deg[j]||(deg[i]==deg[j]&&i>j))g[1][i].push_back(j);
	for(int i=1;i<=n;i++){
		for(int j:g[1][i])
			for(int k:g[0][j])
				if(deg[i]>=deg[k]&&(deg[i]!=deg[k]||i>k))
					ans=(ans+cnt[k])%M,
					++cnt[k],cnt[k]%=M;
		for(int j:g[1][i])
			for(int k:g[0][j])
				cnt[k]=0;
	}
	ans=(M-3*ans%M)%M;
	for(int i=1;i<=n;i++)id[i]=i;
	sort(id+1,id+n+1,[&](int x,int y){return deg[x]<deg[y];});
	for(auto i:edg){
		int x=i[0],y=i[1];
		if(deg[x]==deg[y]&&x>y)swap(x,y);
		if(deg[x]<=deg[y])e[x].push_back(y);
		else e[y].push_back(x);
	}
	for(int i=1;i<=n;i++){
		for(int j:e[i])vis[j]=i;
		for(int j:e[i])
			for(int k:e[j])
				if(vis[k]==i)
					ans=(ans-(deg[i]+deg[j]+deg[k]-6)*3%M+M)%M,
					ans=(ans+M-3)%M;
	}
	for(int i=1;i<=n;i++){
		c[i]=0;
		for(int j:g[0][i])c[i]+=deg[j]-1;
		ans=(ans-3*C(deg[i],3)%M+M)%M;
		ans=(ans+C(c[i],2))%M;
		for(int j:g[0][i])ans=(ans+C(deg[i]-1,2)*(deg[j]-1))%M;
		ans=(ans+C(deg[i],4))%M;
	}
	ans=(ans%M+M)%M;
	cout<<ans<<'\n';
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	int t;cin>>t;
	while(t--)work();
	return 0;
}
/*
1
5 7
1 2
1 4
2 3
5 2
5 3
1 3
2 4
*/
```
