显然合法的 $A$ 需要满足 $A$ 是 $S[1,i]$ 的 border，并且 $A$ 在 $S[1,i]$ 中的不重叠出现次数要 $\ge k$。

那么考虑建出失配树，设 $A=S[1,j]$，那么 $j$ 一定是 $i$ 的祖先。显然如果 $S[1,j]$ 可行，那么 $S[1,fa_j]$ 也可行，所以我们只需要找到深度最大的满足条件的 $j$ 。

我们先对每个 $i$ 预处理出 $i$ 在整个串里的不重叠出现位置的集合 $s_i$。我们可以先通过树上启发式合并维护一个 set 表示以 $i$ 为根的子树里的点所构成的集合，然后求 $s_i$ 可以直接每次在 set 里 lower_bound 找到下一个合法的点。

然后对于每次询问直接倍增就可以了。

时间复杂度 $\mathcal O((n+q)\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,p[200005],j,sz[200005],son[200005],dep[200005],id[200005],nw[200005],cnt,f[200005][25],g[200005][25],q,u,k;
string s;
vector<int>ve[200005],ve2[200005];
set<int>st;
void add(int u,int op){
	if(op==1)st.insert(u);
	else st.erase(st.find(u));
}
void dfs1(int u){
	sz[u]=1,id[u]=++cnt,nw[id[u]]=u;
	for(int v:ve[u]){
		dep[v]=dep[u]+1;
		dfs1(v),sz[u]+=sz[v];
		if(!son[u]||sz[v]>sz[son[u]])son[u]=v;
	}
}
void dfs2(int u,int x){
	for(int v:ve[u]){
		if(v==son[u])continue;
		dfs2(v,1);
	}
	if(son[u])dfs2(son[u],0);
	for(int v:ve[u]){
		if(v==son[u])continue;
		for(int i=id[v];i<id[v]+sz[v];i++)add(nw[i],1);
	}
	add(u,1);
	if(u){
		int now=u;
		while(now<=n){
			ve2[u].emplace_back(now);
			if(*st.rbegin()<now+u)break;
			now=*st.lower_bound(now+u);
		}
	}
	if(x){
		for(int i=id[u];i<id[u]+sz[u];i++)add(nw[i],-1);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>s,s=" "+s;
	for(int i=2;i<=n;i++){
		while(j&&s[j+1]!=s[i])j=p[j];
		if(s[j+1]==s[i])j++,p[i]=j;
	}
	for(int i=1;i<=n;i++)ve[p[i]].emplace_back(i),f[i][0]=p[i];
	dfs1(0),dfs2(0,1);
	for(int i=1;i<=20;i++)for(int j=1;j<=n;j++)f[j][i]=f[f[j][i-1]][i-1];
	cin>>q;
	while(q--){
		cin>>u>>k;
		int now=u;
		for(int i=20;~i;i--)if(f[now][i]){
			int x=upper_bound(ve2[f[now][i]].begin(),ve2[f[now][i]].end(),u)-ve2[f[now][i]].begin();
			if(x<k)now=f[now][i];
		}
		if(k==1)cout<<1<<"\n";
		else cout<<dep[now]-1<<"\n";
	}
	return 0;
}
```
