简单绿题。

题意即给一棵字符树，多次次询问一个模式串在树上任意到根链上的最长不交匹配次数。

因为不交，显然贪心匹配是最优的，匹配一次就删掉即可。考虑加速，如果压缩掉完全相同的模式串，那一个点 $u$ 为末尾，向上长度为 $d$ 的串最多只会匹配到一个询问的模式串。因此考虑对长度做，设当前在考虑所有长度为 $d$ 的答案，只需 dfs 的时候检查 $u$ 向上长度为 $d$ 的串能否匹配到一个模式串，然后检查该串上一次被匹配的位置到 $u$ 是否能再次匹配即可。最后递归撤销。

因为 $\sum len_i\le 10^5$，因此本质不同的 $len$ 只有 $\sqrt {\sum len_i}$ 种，容易发现只需上述检查串使用哈希表优化即可做到 $O(n\sqrt n)$。如果被卡常可以改为非递归遍历，不知道有没有更优复杂度做法。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <set>
#define B 23333
#define mod 16341163
#define ll unsigned long long
using namespace std;

int T,n,q;
int h[mod];
int a[100005];
int F[100005];
int G[100005];
int H[100005];
ll hs[100005];
ll hsq[100005];
ll bin[100005];
int dep[100005];
int stk[100005];
int ans[100005];
vector <int> g[100005];
vector <int> qq[100005];
struct Hash{ll x;int nxt;}e[100005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void init(int u,int fa){
	hs[u]=hs[fa]*B+a[u];
	for(int v:g[u]) if(v^fa) init(v,u);
	return ;
}

inline ll get(int u,int d){return hs[u]-hs[stk[dep[u]-d]]*bin[d];}

inline int Find(ll x){
	for(int i=h[x%mod];i;i=e[i].nxt)
		if(e[i].x==x) return i;
	return 0;
}

inline void addhash(ll x,int v){
	e[v]={x,h[x%mod]};
	h[x%mod]=v;
	return ;
}

inline void work(int u,int fa,int d){
	dep[u]=dep[fa]+1;
	stk[dep[u]]=u;
	int id=0,ff=0,gg=0;
	if(dep[u]>=d){
		ll hs=get(u,d);
		id=Find(hs);
		if(id&&G[id]<=dep[u]-d){
			ff=F[id],gg=G[id];
			G[id]=dep[u];
			F[id]++;
			H[id]=max(H[id],F[id]);
		}
		else id=0;
	}
	for(int v:g[u]) if(v^fa) work(v,u,d);
	if(id) G[id]=gg,F[id]=ff;
	return ;
}

int main(){
	in(T);
	while(T--){
		in(n),in(q);
		bin[0]=1;
		for(int i=1;i<=n;i++){
			in(a[i]);
			g[i].clear();
			bin[i]=bin[i-1]*B;
		}
		for(int i=1;i<n;i++){
			int u,v;
			in(u),in(v);
			g[u].emplace_back(v);
			g[v].emplace_back(u);
		}
		init(1,0);
		int m=0;
		set <int> leng;
		for(int i=1;i<=q;i++) qq[i].clear(),ans[i]=0;
		for(int i=1;i<=q;i++){
			F[i]=G[i]=H[i]=0;
			int len,x;
			ll hs=0;
			in(len);
			leng.insert(len);
			for(int j=1;j<=len;j++) in(x),hs=hs*B+x;
			x=Find(hs);
			if(!x){
				x=++m;
				addhash(hs,m);
			}
			hsq[i]=hs;
			qq[x].emplace_back(i);
		}
		for(int len:leng) work(1,0,len);
		for(int i=1;i<=q;i++) h[hsq[i]%mod]=0;
		for(int i=1;i<=m;i++)
			for(int id:qq[i]) ans[id]=H[i];
		for(int i=1;i<=q;i++) printf("%d\n",ans[i]);
	}

	return 0;
}
```
