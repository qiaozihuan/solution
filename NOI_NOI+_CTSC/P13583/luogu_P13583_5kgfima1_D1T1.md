注意到任意大小为 $n$ 的连通块均经过重心，不妨以重心为根，那么这个连通块必然包含根。也就是说这个连通块是从根向下扩展的一个连通块。对于每个颜色记一个 $0/1$ 变量 $a_i$，表示选哪一个点。设 $p_u$ 表示 $u$ 点是第 $0/1$ 个颜色为 $c_u$ 的点。那么对于每条边 $(u,fa_u)$，有条件 $a_{c_u}=\neg p_u\vee a_{c_{fa_u}}=p_{fa_u}$，直接跑 2-SAT 即可，时间复杂度 $\mathcal O(n)$。



```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,n,c[200005],u,v,p1[200005],p2[200005],fa[200005],sz[200005],fr[200005],dfn[200005],low[200005],st[200005],top,ins[200005],cntt,cnt,rt,mx;
vector<int>ve[200005],ve2[200005];
void dfs(int u,int f,int op){
	fa[u]=f,sz[u]=1;int maxx=0;
	for(int v:ve[u])if(v!=f)dfs(v,u,op),sz[u]+=sz[v],maxx=max(maxx,sz[v]);
	maxx=max(maxx,2*n-sz[u]);if(op&&maxx<mx)mx=maxx,rt=u;
}
void tarjan(int u){
	low[u]=dfn[u]=++cnt,st[++top]=u,ins[u]=1;
	for(int v:ve2[u]){
		if(!dfn[v])tarjan(v),low[u]=min(low[u],low[v]);
		else if(ins[v])low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]){
		cntt++;
		do{
			fr[st[top]]=cntt;
			ins[st[top]]=0;
		}while(st[top--]!=u);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t;
	while(t--){
		cin>>n,rt=0,mx=1e18,cnt=cntt=top=0;
		for(int i=1;i<=2*n;i++)cin>>c[i],ve[i].clear(),ve2[i].clear(),dfn[i]=low[i]=st[i]=ins[i]=fr[i]=p1[i]=p2[i]=0;
		for(int i=1;i<2*n;i++)cin>>u>>v,ve[u].emplace_back(v),ve[v].emplace_back(u);
		dfs(1,0,1),dfs(rt,0,0);
		for(int i=1;i<=2*n;i++){
			if(!p1[c[i]])p1[c[i]]=i;
			else p2[c[i]]=i;
		}
		for(int i=1;i<=n;i++){
			int x=p1[i],y=p2[i];
			if(fa[x]){
				if(p1[c[fa[x]]]==fa[x])ve2[i].emplace_back(c[fa[x]]),ve2[c[fa[x]]+n].emplace_back(i+n);
				else ve2[i].emplace_back(c[fa[x]]+n),ve2[c[fa[x]]].emplace_back(i+n);
			}
			if(fa[y]){
				if(p1[c[fa[y]]]==fa[y])ve2[i+n].emplace_back(c[fa[y]]),ve2[c[fa[y]]+n].emplace_back(i);
				else ve2[i+n].emplace_back(c[fa[y]]+n),ve2[c[fa[y]]].emplace_back(i);
			}
		}
		for(int i=1;i<=2*n;i++)if(!dfn[i])tarjan(i);
		int flag=1;
		for(int i=1;i<=n;i++)if(fr[i]==fr[n+i])flag=0;
		if(!flag){cout<<"-1\n";continue;}
		for(int i=1;i<=n;i++){if(fr[i]<fr[n+i])cout<<p1[i]<<" ";else cout<<p2[i]<<" ";}cout<<"\n";
	}
} 
```
