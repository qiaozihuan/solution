这都写的是啥。

树上点对路径，考虑点分治。

将 $T$ 重复拼接正无穷次，得到 $T^{\infty}$。

对于分治重心 $rt$，如果一个点对满足 $i\to rt$ 的路径字符按照顺序写下来可以匹配 $T^{\infty}$ 的前 $u$ 位，且 $rt\to j$ 的路径字符按照顺序可以匹配 $T^{+\infty}$ 的后 $v$ 位，且满足 $u+v\equiv 1\pmod{m}$，则 $(i,j)$ 是一个合法点对。

根据 $rt\to i$ 的路径长度 $d_i$，可以知道 $i$ 具体能匹配到 $T^{+\infty}$ 的前/后几位。在 DFS 过程中记录 $rt\to i$ 的哈希值和距离，并判断在模 $m$ 意义下能匹配的前后缀长度。

最后在统一计算时开个桶去统计。

显然不可能把 $T^{\infty}$ 真搞出来，只需要重复拼接 $T$ 到 $T'$ 末尾直到 $|T'|\ge n$ 即可。

```cpp
#include <bits/stdc++.h>
#define mp make_pair
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=1e6+10;
typedef unsigned long long ull;
const int B=1331;
ull sf[N],pr[N],pw[N];
char s[N],t[N];
int T,n,m,mx[N],siz[N],rt,vis[N],tot;
int f[N],g[N],tf[N],tg[N];
long long ans;
vector<int>G[N];
pair<int,int>p[N];
void clear(){
	ans=0;
	for(int i=1;i<=n;i++){
		G[i].clear();
		vis[i]=0;
	}
	return;
}
void add(int x,int y){
	G[x].push_back(y);
}
void dfs(int x,int fa,int sum){
	siz[x]=1,mx[x]=0;
	for(auto y:G[x]){
		if(vis[y]||y==fa)continue;
		dfs(y,x,sum);
		siz[x]+=siz[y];
		mx[x]=max(mx[x],siz[y]);
	}
	mx[x]=max(mx[x],sum-siz[x]);
	if(mx[x]<mx[rt])rt=x;
	return;
}
void DFS(int x,int fa,int tp,int d,ull hs){
	p[++tot]=mp(x,tp);
	if(hs==pr[d])f[x]=(d-1)%m+1;
	if(hs==sf[d])g[x]=(d-1)%m+1;
	for(auto y:G[x]){
		if(y==fa||vis[y])continue;
		DFS(y,x,tp,d+1,hs*B+s[y]);
	}
	return;
}
void calc(int u){
	tot=0;
	for(auto v:G[u]){
		if(vis[v])continue;
		DFS(v,u,v,2,s[u]*B+s[v]);
	}
	int i=1,j=1;
	for(;i<=tot;i++){
		while(j<=tot&&p[j].se!=p[i].se){
			tg[g[p[j].fi]]++;
			j++;
		}
		ans+=tg[m-f[p[i].fi]+1];
	}
	for(j--;j>=1;j--)tg[g[p[j].fi]]--;
	i=tot,j=tot;
	for(;i>=1;i--){
		while(j>=1&&p[j].se!=p[i].se){
			tg[g[p[j].fi]]++;
			j--;
		}
		ans+=tg[m-f[p[i].fi]+1];
	}
	for(j++;j<=tot;j++)tg[g[p[j].fi]]--;
	for(int i=1;i<=tot;i++){
		if(f[p[i].fi]==m)ans++;
		if(g[p[i].fi]==m)ans++;
		f[p[i].fi]=g[p[i].fi]=0;
	}
	if(m==1&&s[u]==t[1])ans++;
	return;
}
void solve(int u,int sum){
	vis[u]=1;
	calc(u);
	for(auto v:G[u]){
		if(vis[v])continue;
		int sz=(siz[v]>siz[u]?sum-siz[u]:siz[v]);
		rt=0,dfs(v,u,sz),solve(rt,sz);
	}
	return;
}
void work(){
	scanf("%d %d",&n,&m);
	scanf("%s",s+1);
	for(int i=1,u,v;i<n;i++){
		scanf("%d %d",&u,&v);
		add(u,v),add(v,u);
	}
	scanf("%s",t+1);
	for(int i=1;i<=n;i++)pr[i]=pr[i-1]+t[(i-1)%m+1]*pw[i-1];
	for(int i=1;i<=n;i++)sf[i]=sf[i-1]+t[m-(i-1)%m]*pw[i-1];
	mx[0]=1e9,rt=0;
	dfs(1,0,n),solve(rt,n);
	printf("%lld\n",ans);
	return;
}
int main(){
	scanf("%d",&T);pw[0]=1;
	for(int i=1;i<=1000000;i++)pw[i]=pw[i-1]*B;
	while(T--){
		work();
		clear();
	}
	return 0;
}
```
