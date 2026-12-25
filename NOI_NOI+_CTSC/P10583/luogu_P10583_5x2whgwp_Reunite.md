先考虑 $n\le 10^6$ 怎么做，显然可以直接求出 $d_i$ 表示 $i$ 到根链上边权异或和，那么把 $d_i$ 全部丢到桶里，FWT 一下，取指数的一半用快速幂算一下即可做到 $O(n\log n)$。

考虑非叶节点很少，只有 $\sqrt n$ 个，先暴力预处理这些点的 $d_i$，考虑剩下的所有点一定是叶节点，且父亲一定在 $\sqrt n$ 个点内。注意到此时对于一个点，它连向所有叶节点的权值变化连续，如果我们取一个较好的阈值，比如 $39999$，那么所有边权都是形如 $d_i\oplus_{j\le r_i}j$ 的形式的，我们希望把这些统一在桶上修改。

直接暴力可以通过，常数极小，但是非常不优美，考虑一个 $x$ 可以被哪些 $(d_i,r_i)$ 贡献到，有 $d_i\oplus y=x$，$y=x\oplus d_i \le r_i$，这个是经典问题，丢到 trie 树上每次走限制最严的边给令一边合法时打标记即可。

复杂度 $O(\sqrt n\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <cmath>
#include <vector>
using namespace std;

#define int long long
#define mod 998244353
#define B 39999ll
#define V 65536ll

int n,tot=1;
int d[B+5];
int f[2*V+5];
int tg[4*V+5];
int ed[2*V+5];
int ch[4*V+5][2];
vector <pair <int,int>> g[B+5];

inline void dfs(int u){
	for(auto tmp:g[u]){
		int v=tmp.first,w=tmp.second;
		d[v]=d[u]^w;
		dfs(v);
	}
	return ;
}

inline void FWT(int op){
	for(int o=2,k=1;o<=V;o<<=1,k<<=1){
		for(int i=0;i<=V;i+=o){
			for(int j=0;j<k;j++){
				int x=f[i+j],y=f[i+j+k];
				if(op==1){
					f[i+j]=(x+y)*op;
					f[i+j+k]=(x-y)*op;
				}
				else{
					f[i+j]=(x+y)/2;
					f[i+j+k]=(x-y)/2;
				}
			}
		}
	}
	return ;
}

inline int calc(int x,int k){
	int tmp=1;
	while(k){
		if(k&1) tmp=tmp*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return tmp;
}

inline int ins(int x){
	int u=1;
	for(int i=16;i>=0;i--){
		int k=(x>>i)&1;
		if(!ch[u][k]) ch[u][k]=++tot;
		u=ch[u][k];
	}
	return u;
}

inline void ins(int u,int x,int y,int d){
	if(!u) return ;
	if(d<0){tg[u]++; return ;}
	int k=(x>>d)&1;
	if((y>>d)&1){
		tg[ch[u][k]]++;
		ins(ch[u][k^1],x,y,d-1);
	}
	else ins(ch[u][k],x,y,d-1);
	return ;
}

inline void down(int u){
	if(!u) return ;
	tg[ch[u][0]]+=tg[u];
	tg[ch[u][1]]+=tg[u];
	down(ch[u][0]),down(ch[u][1]);
	return ;
}

signed main(){
	scanf("%lld",&n);
	for(int i=2;i<=min(n,B);i++){
		int fa=(int)sqrt(i);
		g[fa].push_back({i,i-fa*fa});
	}
	dfs(1);
	for(int i=1;i<=min(n,B);i++) f[d[i]]++;
	if(n>B){
		for(int i=0;i<=V;i++) ed[i]=ins(i);
		for(int i=(int)sqrt(B+1);i<=B;i++){
			int r=min(n,(i+1)*(i+1)-1)-i*i;
			if(r<0) break;
			ins(1,d[i],r,16);
		}
		down(1);
		for(int i=0;i<=V;i++) f[i]+=tg[ed[i]];
	}
	FWT(1);
	for(int i=0;i<=V;i++) f[i]=f[i]*f[i];
	FWT(2);
	int ans=1;
	for(int i=1;i<=V;i++) ans=ans*calc(i,f[i]/2%(mod-1))%mod;
	printf("%lld\n",ans);

	return 0;
}
```
