支持好写好调的正义分块。

首先，建出虚树后这个问题变成删去一些点使得根不再需要在虚树中出现。

假若根的度数本来就小于等于 $1$ 就把根删去。

否则可以贪心地保留一个最大子树，然后把其他子树连带根一起删掉。

现在只剩怎么维护的问题了。

接下来考虑根号分治，

假设根的度数小于等于 $\sqrt n$ 则暴力枚举子树，并用一个 $O(\sqrt n)$ 修改 $O(1)$ 查询的值域分块维护子树内关键点数量。

否则考虑直接把每个子树内的点暴力染色，并在修改时顺带修改子树的信息，由于度数大于 $O(\sqrt n)$ 的点只有 $O(\sqrt n)$ 个，所以这么做复杂度仍然是 $O(n \sqrt n)$ 的，为了节省空间，这里需要离线操作并把询问挂在虚树的根上跑。

最终我们得到一个时间复杂度 $O(n \sqrt n)$ 空间复杂度 $O(n)$ 的算法，而且常数极小跑的飞快。

```cpp
#include<bits/stdc++.h>
//#define int long long
//#define lowbit(x) (x&-(x))
using namespace std;
const int maxn = 2e5+115;
const int B = 550;
const int warma = 550;
int top[maxn],fa[maxn],sz[maxn],son[maxn],d[maxn],L[maxn],R[maxn],dfncnt,dep[maxn];
vector<int> vec[maxn];
vector<int> edge[maxn];
string s[maxn];
int X[maxn];
int answer[maxn];
struct block{
	int pre[700];
}cnt[700];
int cnt_pre[700];
inline void add(int x,int val){
	int sum = x/B;
	x%=B;
	if(x==0) sum--,x+=B;
	for(int i=x;i<=B;++i) {
		cnt[sum].pre[i]+=val;
	}
	for(int i=sum;i<=B;++i) cnt_pre[i]+=val;
}
inline int query(int l,int r){
	if(l>r) return 0;
	int lc=l/B;
	l%=B;
	int rc=r/B;
	r%=B;
	if(l==0) lc--,l+=B;
	if(r==0) rc--,r+=B;
	if(lc==rc) return cnt[lc].pre[r]-cnt[rc].pre[l-1];
	int res=0;
	res+=cnt[lc].pre[B]-cnt[lc].pre[l-1];
	res+=cnt[rc].pre[r];
	res+=cnt_pre[rc-1]-cnt_pre[lc];
	return res;
}
void dfs(int u){
	dep[u]=dep[fa[u]]+1;
	L[u]=++dfncnt;
	sz[u]=1;
	for(int v:edge[u]){
		if(v==fa[u]) continue;
		d[u]++;
		fa[v]=u;
		dfs(v);
		sz[u]+=sz[v];
		if(sz[v]>sz[son[u]]) son[u]=v;
	}
	R[u]=dfncnt;
}
void init(int u,int tp){
	top[u]=tp;
	for(int v:edge[u]){
		if(v==fa[u]) continue;
		if(v==son[u]) init(v,tp);
		else init(v,v);
	}
}
int LCA(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]<dep[v]) swap(u,v);
	return v;
}
int n,q;
set< pair<int,int> > S;
int col[maxn];
int sum[maxn];
int w[maxn],Cnt[maxn],res;
void solve(int u,int cl){
	col[u]=cl;
	for(int v:edge[u]){
		if(v==fa[u]) continue;
		solve(v,cl);
	}
}
void Add(int u){
	if(u==0) return ;
	Cnt[w[u]]--;
	w[u]++;
	Cnt[w[u]]++;
	if(w[u]>res) res=w[u];
}
void Del(int u){
	if(u==0) return ;
	Cnt[w[u]]--;
	w[u]--;
	Cnt[w[u]]++;
	if(w[u]+1==res&&Cnt[w[u]+1]==0) res=w[u];
}
bool flag[maxn];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	dfs(1);
	init(1,1);
	for(int i=1;i<=q;i++){
		string opt;
		int x;
		cin>>opt>>x;
		s[i]=opt;
		X[i]=x;
		if(opt=="Real"){
			S.insert(make_pair(L[x],x));
			add(L[x],1);
		}
		else{
			S.erase(make_pair(L[x],x));
			add(L[x],-1);
		}
		if(S.size()==0){
			answer[i]=0;
			continue;
		}
		int lca=LCA((*S.begin()).second,(*S.rbegin()).second);
		if(d[lca]<=warma){
			int mx=0,t=0;
			for(int v:edge[lca]){
				if(v==fa[lca]) continue;
				mx=max(mx,query(L[v],R[v]));
				t+=(query(L[v],R[v])==0?0:1);
			}
			if(t>1) answer[i]+=S.size()-mx;
			else answer[i]+=query(L[lca],L[lca]);
		}
		else{
			vec[i].push_back(lca);
		}
		sum[i]=S.size();
	}
	for(int i=1;i<=n;i++){
		if(d[i]<=warma) continue;
		memset(col,0,sizeof(col));
		memset(w,0,sizeof(w));
		memset(Cnt,0,sizeof(Cnt));
		memset(flag,0,sizeof(flag));
		res=0;
		for(int v:edge[i]){
			if(v==fa[i]) continue;
			solve(v,v);
		}
		Cnt[0]+=d[i];
		for(int j=1;j<=q;j++){
			if(s[j]=="Real") flag[X[j]]=true,Add(col[X[j]]);
			else flag[X[j]]=false,Del(col[X[j]]);
			for(int lca:vec[j]){
				if(lca==i){
					if(d[i]-Cnt[0]>1) answer[j]+=(sum[j]-res);
					else answer[j]+=flag[i];
				}
			}
		}
	}
	for(int i=1;i<=q;i++) cout<<answer[i]<<'\n';
	return 0;
}
```
