## 解法

对于最小生成树问题，首先考虑 kruskal。  
把 $n^2$ 条边都连出来可以得到 $30$ 分，考虑去除无用的边。  

首先如果有两张卡片的 $P$ 相同，把它们连在一起的贡献显然为 $0$，所以需要去重。  
接着考虑一条边的边权 $\min(P_i \bmod P_j,P_j\bmod P_i)$，其实就是 $\max(P_i,P_j)\bmod \min(P_i,P_j)$。  
所以对 $P$ 序列排一遍序，这样 $i,j$（$1\le i<j\le n$）的边权即为 $P_j\bmod P_i$。  

对于每个 $P_i$，我们可以枚举它的倍数 $d$，找到在 $[dP_i,(d+1)P_i)$ 之间最小的 $P_j$。  
则边 $(i,j,P_j\bmod P_i)$ 是有用的，可能被选入最小生成树中。  
考虑证明这样一定不会更劣：  

+ 设一个数 $x$ 连的不是区间内最小的 $y$，而是稍大的 $z$。  
+ 显然有 $x<y<z,y\bmod x<z\bmod x$。  
+ 连 $(x,z)$ 的边权为 $z\bmod x$，连 $(x,y),(y,z)$ 的边权为 $z\bmod y+y\bmod x$。  
+ 设 $d$ 为当前枚举的倍数，则有 $\lfloor\dfrac{z}{x}\rfloor=\lfloor\dfrac{y}{x}\rfloor=d$。  
+ 原边权为 $z-d\times x$，新边权为 $z-y\times\lfloor\dfrac{z}{y}\rfloor+y-d\times x$。  
+ 显然前者一定不大于后者。  
 
记 $V$ 为 $\max_{i=1}^{n}P_i$，这样边集最多是 $O(V\log V)$ 的，在 5s 的时限下可以通过。  

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
#define all(x,l,r) &(x)[l],&(x)[r]+1
#define epb emplace_back
struct edge{
	int u,v,w;
	edge(int _u=0,int _v=0,int _w=0){
		u=_u;v=_v;w=_w;
	}
};
int n,mx,ans,p[N],fa[N],siz[N];
vector <edge> e;
int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	per(i,1,n) cin>>p[i],mx=max(mx,p[i]);
    sort(all(p,1,n));
    n=unique(all(p,1,n))-p-1;
	iota(all(fa,1,n),1);
	fill(all(siz,1,n),1);
	per(i,1,n){
		for(int j=p[i];j<=mx;j+=p[i]){
			int k=lower_bound(p+i+1,p+n+1,j)-p;
			if(k<=n&&p[k]/p[i]==j/p[i])
				e.epb(i,k,p[k]%p[i]);
		}
	}
	sort(e.begin(),e.end(),[](const edge &x,const edge &y){
		return x.w<y.w;
	});
	for(auto x:e){
		int u=find(x.u),v=find(x.v);
		if(u==v) continue;
		ans+=x.w;
		if(siz[u]>siz[v]) swap(u,v);
		fa[u]=v;siz[v]+=siz[u];
	}
	cout<<ans<<'\n';
	return 0;
}
```
