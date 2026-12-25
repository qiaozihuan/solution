# Solution

这个题的意思是说，给定字符集 $S$。每次询问 $S$ 中有多少个串 $T$，满足其前缀为 $A$，后缀为 $B$，且 $|T| \ge |A|+|B|$。

将所有询问写成 $B*A$ 并且插入 AC 自动机中。对于 $S$ 中每个字符串 $T$，将 $T*T$ 在 AC 自动机上遍历，标记所有遍历的点。

如果一个询问在 fail 树上包含了 $T*T$ 经过的节点，那么它就能被 $T$ 覆盖到。所以求出 $T$ 遍历过的所有点的虚树即可。

然后转化为子树内信息查询，可以转 DFS 序之后使用扫描线。

复杂度 $O(n \log n)$。

Warning：本人习惯使用 vector 实现扫描线，空间常数太大难以通过（其实把 vector 换成前向星或者进行归并很容易通过，但是我——懒！）。赌一波 AC 自动机上节点不会太多，事实确实如此。正式比赛当然不能像我这样干。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1.5e6+10;
int n,q,fail[MAXN],lim[MAXN],sze[MAXN],s[MAXN],dep[MAXN],id[MAXN],dfn[MAXN],tot,ans[MAXN],tr[MAXN][27],fa[MAXN][24];
string T[MAXN];
vector<pair<int,int>> upd[MAXN];
vector<pair<int,int>> qr[MAXN];
int lca(int u,int v) {
	if(dep[u]<dep[v]) swap(u,v);
	int dt=dep[u]-dep[v];
	ffor(i,0,22) if(dt&(1<<i)) u=fa[u][i];
	if(u==v) return u;
	roff(i,22,0) if(fa[u][i]!=fa[v][i]) u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}
int insert(string S) {
	int u=0;
	for(auto ch:S) {
		if(!tr[u][ch-'a']) tr[u][ch-'a']=++tot;
		u=tr[u][ch-'a'];
	}
	return u;
}
vector<int> G[MAXN];
void build(void) {
	queue<int> q;
	ffor(i,0,26) if(tr[0][i]) q.push(tr[0][i]);
	while(!q.empty()) {
		int u=q.front();q.pop();
		dep[u]=dep[fail[u]]+1,fa[u][0]=fail[u],G[fail[u]].push_back(u);
		ffor(i,1,22) fa[u][i]=fa[fa[u][i-1]][i-1];
		ffor(i,0,26) if(tr[u][i]) fail[tr[u][i]]=tr[fail[u]][i],q.push(tr[u][i]);
		else tr[u][i]=tr[fail[u]][i];
	}
	return ;
}
void dfs(int u) {sze[u]=1,dfn[u]=++tot;for(auto v:G[u]) dfs(v),sze[u]+=sze[v];return ;}
void add(string T,int len) {
	vector<int> p;
	int u=0;
	p.push_back(0);
	for(auto ch:T) u=tr[u][ch-'a'],p.push_back(u);
	sort(p.begin(),p.end()),p.erase(unique(p.begin(),p.end()),p.end());
	sort(p.begin(),p.end(),[&](int A,int B) {return dfn[A]<dfn[B];});
	int lst=-1;
	for(auto id:p) {
		upd[dfn[id]].push_back({len,1});
		if(lst!=-1) upd[dfn[lca(lst,id)]].push_back({len,-1});
		lst=id;
	}
	return ;
}
void update(int pos,int v) {pos=tot-pos+1;while(pos<=tot+1) s[pos]+=v,pos+=pos&-pos;return ;}
int query(int pos) {pos=tot-pos+1;int ans=0;while(pos) ans+=s[pos],pos-=pos&-pos;return ans;}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>T[i];
	ffor(i,1,q) {
		string qr;
		cin>>qr;
		string A,B;
		int op=0;
		for(auto ch:qr) {
			if(ch=='*') op=1;
			else if(!op) A+=ch;
			else B+=ch;	
		}
		id[i]=insert(B+"{"+A),lim[i]=qr.size()-1;
	}
	build(),tot=0,dfs(0);
	ffor(i,1,n) add(T[i]+"{"+T[i],T[i].size());
	ffor(i,1,q) qr[dfn[id[i]]-1].push_back({lim[i],-i}),qr[dfn[id[i]]+sze[id[i]]-1].push_back({lim[i],i});
	ffor(i,1,tot) {
		for(auto pr:upd[i]) update(pr.first,pr.second);
		for(auto pr:qr[i]) {
			int lim=pr.first,id=pr.second;
			if(id>0) ans[id]+=query(lim);
			else ans[-id]-=query(lim);	
		}
	}
	ffor(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
