不错的题。

首先发现在一条路径中，一个点的贡献只用算最后出现的时间即可。

但是由于询问是确定终点，正着不好做，所以我们考虑将整个图反过来，也就是建反边。

那么对于一条路径，一个点 $u$ 的贡献就是 $(s-t_u)f_u$，其中 $t_u$ 表示 $u$ 在这条路径上最早出现的时间，拆开式子，对于每个点分别算 $s\times f_u$ 和 $t_uf_u$。

发现 $n$ 很小，考虑状压，对于一种状态 $S$，我们设 $sum_S$ 表示 $S$ 状态下 $f$ 的和，$F_{S,u}$ 表示在 $S$ 状态下，以 $u$ 为起点（反图中），$t_xf_x$ 的和的最小值，其中 $x$ 是以 $u$ 开头路径中的一点（包含 $u$）。$sum$ 数组和 $F$ 数组均可简单预处理。


那么对于一个 $S$，最优的答案就是 $s\times sum_S-F_{S,e}$。

这样我们直接算答案时间复杂是 $O(q2^n)$ 的，但是可以发现求答案的形式就是个一次函数，所以直接李超树即可。

时间复杂度 $O(2^nn(n+\log V)+q\log V)$。其中 $V$ 是时间的最大值。


注意此题李超树会炸 long long，记得乘的时候开一下 __int128。

```cpp
#include<bits/stdc++.h>
#define int __int128
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=(1<<18)+5,inf=1e18,V=1e9;
int n,m,q;
int a[Maxn],sum[Maxn];
int e[20][20];
int f[Maxn][20];
struct point{
	int k,b;
	inline int get(int x){return k*x+b;}
};
struct tree{
	struct Tree{
		int ls,rs;point data;
	}t[Maxn*20];
	int root,cnt;
	void change(int&x,int l,int r,point g){
		if(!x)x=++cnt,t[x]={0,0,{0,-inf}};int mid=l+r>>1;
		if(t[x].data.get(mid)<g.get(mid))swap(t[x].data,g);
		if(l==r)return;
		if(t[x].data.get(l)<g.get(l))change(t[x].ls,l,mid,g);
		if(t[x].data.get(r)<g.get(r))change(t[x].rs,mid+1,r,g);
	}
	int query(int x,int l,int r,int d){
		if(l==r)return t[x].data.get(d);
		int mid=l+r>>1;
		if(mid>=d)return max(t[x].data.get(d),query(t[x].ls,l,mid,d));
		return max(t[x].data.get(d),query(t[x].rs,mid+1,r,d));
	}
}T[20];
signed main(){
	n=read();m=read();
	for(int i=1;i<=n;i++)T[i].t[0]={0,0,{0,-inf}};
	memset(f,0x7f,sizeof f);
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)e[i][j]=inf;
	for(int i=1;i<=n;i++)a[1<<i-1]=read(),f[1<<i-1][i]=0,T[i].change(T[i].root,1,V,{a[1<<i-1],0});
	for(int i=1;i<=m;i++){
		int u=read(),v=read(),w=read();
		e[u][v]=w;
	}
	for(int k=1;k<=n;k++)for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)e[i][j]=min(e[i][j],e[i][k]+e[k][j]);
	for(int s=1;s<(1<<n);s++)sum[s]=sum[s^(s&-s)]+a[(s&-s)];
	for(int s=1;s<(1<<n);s++){
		if(__builtin_popcount(s)==1)continue;
		for(int i=1;i<=n;i++){
			if((s>>i-1)&1){
				for(int j=1;j<=n;j++)
					if(i!=j&&((s>>j-1)&1))f[s][i]=min(f[s^(1<<i-1)][j]+e[j][i]*sum[s^(1<<i-1)],f[s][i]);
				T[i].change(T[i].root,1,V,{sum[s],-f[s][i]});
			}
		}
	}
	q=read();
	while(q--){
		int ti=read(),u=read();
		printf("%lld\n",(long long)T[u].query(T[u].root,1,V,ti));
	}
	return 0;
}


```
