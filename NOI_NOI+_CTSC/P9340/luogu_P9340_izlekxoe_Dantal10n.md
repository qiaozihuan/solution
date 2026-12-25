鉴于本题已有的树剖题解全都求了区间 LCA，下面记录一个更为简明的做法。

包含 ${a_l,a_{l+1},\cdots,a_r}$ 中所有节点的最小联通块 $=\bigcup_{i=l}^{r-1} \text{PATH}(a_i,a_{i+1})$。

直接将相邻两点间路径树剖拆成 $\log_2n$ 个 dfs 序上区间。

题目变为有 $m\log_2n$ 个值域为 $[1,n]$ 的区间 $[cl_i,cr_i]$，每次给出 $l,r$ 询问 $\bigcup_{i=l}^{r} [cl_i,cr_i]$（$l,r+1$ 总共只有 $m$ 种取值，但好像没啥用）。

扫描线一下变成区间覆盖和全局 $\ge v$ 的数个数查询，可以简单用颜色段均摊和树状数组维护。

时间复杂度 $O(m\log_2n\log_2m)$。

超短 1.5KB 代码：
```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
int n,m,q,a[N],ql[N],qr[N],p[N],bit[N];
int son[N],sz[N],timer,tI[N],id[N],tp[N],ans[N],d[N];
vector<int> to[N],qq[N];
void add(int u,int v){to[u].push_back(v);}
void dfs(int u){
	sz[u]=1;
	for(int v:to[u])if(v^p[u]){
		d[v]=d[u]+1,p[v]=u,dfs(v),sz[u]+=sz[v];
		if(sz[v]>sz[son[u]])son[u]=v;
	}
}
void sfd(int u){
	id[tI[u]=++timer]=u;
	if(son[u])tp[son[u]]=tp[u],sfd(son[u]);
	for(int v:to[u])if(v^p[u])if(v^son[u])tp[v]=v,sfd(v);
}
void upd(int x,int val){while(x<=m)bit[x]+=val,x+=x&-x;}
int qry(int x){int r=0;while(x)r+=bit[x],x-=x&-x;return r;}
map<int,int> mp;
void spt(int x){auto it=prev(mp.upper_bound(x));mp[x]=it->second;}
void asn(int l,int r,int v){
	spt(l),spt(r+1);
	auto it=mp.find(l);
	while(it->first<=r){
		int len=next(it)->first-it->first;
		upd(it->second,-len);
		it=mp.erase(it);
	}
	mp[l]=v,upd(v,r-l+1);
}
signed main(){
    cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>q;
	for(int i=1,u,v;i<n;i++)
		cin>>u>>v,add(u,v),add(v,u);
	dfs(1),tp[1]=1,sfd(1);
	for(int i=1;i<=m;i++)cin>>a[i];
	for(int i=1;i<=q;i++){
		cin>>ql[i]>>qr[i];
		if(ql[i]==qr[i])ans[i]=1;
		else qq[qr[i]].push_back(i);
	}
	mp[1]=1,upd(1,n),mp[n+1]=-1;
	for(int i=2;i<=m;i++){
		int u=a[i-1],v=a[i];
		while(tp[u]^tp[v]){
			if(d[tp[u]]<d[tp[v]])swap(u,v);
			asn(tI[tp[u]],tI[u],i),u=p[tp[u]];
		}
		if(d[u]<d[v])swap(u,v);
		asn(tI[v],tI[u],i);
		for(int j:qq[i])
			ans[j]=n-qry(ql[j]);
	}
	for(int i=1;i<=q;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```

附：“将相邻两点间路径树剖拆成 $\log_2n$ 个区间”时，用正常的 LCA 做法非常不牛。来自 @[0x3b800001](https://www.luogu.com.cn/user/306090) 的牛气冲天拆法：
```cpp
map<int,bool>D;
for(int i=u;i;i=fa[top[i]])
	D[dfn[top[i]]]^=1,D[dfn[i]+1]^=1;
for(int i=v;i;i=fa[top[i]])
	D[dfn[top[i]]]^=1,D[dfn[i]+1]^=1;
int l=1;
bool sd=0;
for(auto[i,d]:D){
	if(sd)intervals.push_back(make_pair(l,i-1));
	l=i,sd^=d;
}
```
