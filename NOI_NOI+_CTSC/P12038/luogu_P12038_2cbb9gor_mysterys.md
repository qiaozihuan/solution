考虑如果没有这棵树：在一个序列上，选一些点让他们的点权和模 $M$ 的余数最大。

这是折半搜索的典题。

现在把问题放在树上，考虑折半搜索的本质：找到两个大小大约是 $2^{n/2}$ 的集合，用他们快速找出原来的大小为 $2^{n}$ 集合的答案。

我们现在相当于要找出两个子树，用最暴力的方法分别找出答案。然后快速合并。

我们发现：当根为树的重心时，刚好有最大子树的大小 $\le n/2$ 这个性质。我们可以把所有子树分成大小相近的两组。

对于没有经过根的答案，直接暴力做就行了。

对于有经过根的答案，先分别把答案存到一个 vector 里。然后二分地找即可。

实现的时候枚举联通块可能比较麻烦，可以转成 dfs 序后直接枚举，注意卡常即可。

# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define FILE(x) freopen(x".in","r",stdin); freopen(x".out","w",stdout);
#define int long long
#define eb emplace_back
const int N=35;
int n,mod,dad[N];
vector<int>g[N];
vector<int>s;
int a[N];
int sz[N],rt,ans;
int b[N],len,fa[N]; 
bool vis[N];
vector<int>S[2];
int dfn[N],id[N];
int t;
int R[N];
inline void upd(int &x ,int y){
	x+=y; while(x>=mod)x-=mod;
}
inline void ins(int x){
	s.insert(upper_bound(s.begin(),s.end(),x),x);
}
inline void dfs(int u,int pa,int op){
	sz[u]=1;dad[u]=pa;
	if(op) {dfn[u]=++t;id[t]=u;}
	int val=0;
	for(int v:g[u]){
		if(v==dad[u]) continue;
		dfs(v,u,op); sz[u]+=sz[v];	val=max(val,sz[v]);	
	}
	val=max(val,n-sz[u]);
	if(val<=n/2) rt=u;
	if(op) R[u]=t;
}
inline int find(int x){ return fa[x]==x ? fa[x] : fa[x]=find(fa[x]); }
inline void merge(int x,int y){
	x=find(x);y=find(y);
	if(x==y) return;
	fa[x]=y;
}
inline int get(){
	if(!len) return 0; 
	int res=0,cnt=0;
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=len;i++) vis[b[i]]=1;
	for(int i=1;i<=len;i++) if(vis[dad[b[i]]]) merge(dad[b[i]],b[i]);
	for(int i=1;i<=len;i++) {
		cnt+=((find(b[i])==b[i]) ? 1 : 0);
		upd(res,a[b[i]]);
	} 
	for(int i=1;i<=len;i++) vis[b[i]]=0;
	return cnt==1 ? res : 0;
}
inline int get_val(int x){
	int id=lower_bound(s.begin(),s.end(),x)-s.begin();
	if(s.empty()) return 0;
	if(s.back()<x) return s.back();
	if(s[0]>=x) return 0;
	while(s[id]>=x) --id;
	return s[id];
}
inline void solve1(int u,int up){
	if(u==up+1) return ans=max(ans,get()),void();
	b[++len]=id[u];
	solve1(u+1,up);
	b[len--]=0;
	solve1(u+1,up);
}
inline void solve2(int u,int up,int op){
	if(u==up+1){
		if(op==1) {
			int val=(get()-a[rt]+mod)%mod;
			if(!get()) return;
			while(val>=mod) val-=mod;
			ans=max(ans,(val+get_val(mod-val))%mod);
		}else {
			ins(get()); ans=max(ans,get());
		}
		return;
	}
	b[++len]=id[u];
	solve2(u+1,up,op);
	b[len--]=0;
	solve2(u+1,up,op);
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>mod;
	for(int i=2;i<=n;i++) { cin>>dad[i]; g[dad[i]].eb(i); g[i].eb(dad[i]); }
	for(int i=1;i<=n;i++) cin>>a[i];
	if(n==1) return cout<<(a[1]%mod),0;
	dfs(1,0,0); dfs(rt,0,0);
	stable_sort(g[rt].begin(),g[rt].end(),[&](int x,int y){return sz[x]<sz[y];});
	S[0].eb(*(g[rt].rbegin()));
	int sum=0,val=sz[*g[rt].rbegin()];
	for(int i=0;i<(int)g[rt].size()-1;i++) sum+=sz[g[rt][i]];
	for(int i=0;i<(int)g[rt].size()-1;i++){
		if(val+sz[g[rt][i]]<=sum-sz[g[rt][i]]){
			sum-=sz[g[rt][i]];val+=sz[g[rt][i]];
			S[0].eb(g[rt][i]);
		}else S[1].eb(g[rt][i]);
	}
	g[rt].clear();
	for(int v:S[0]) g[rt].eb(v);
	for(int v:S[1]) g[rt].eb(v);
	dfs(rt,0,1);
	solve1(dfn[rt]+1,R[*S[0].rbegin()]);
	if(!S[1].empty())solve1(dfn[*S[1].begin()],R[*S[1].rbegin()]);
	b[len=1]=rt; 
	solve2(dfn[*S[0].begin()],R[*S[0].rbegin()],0); 
	if(!S[1].empty())solve2(dfn[*S[1].begin()],R[*S[1].rbegin()],1); 
	b[len--]=0; 
	cout<<ans;
	return 0;
}
```
