如何呢，比较菜，一段时间不打树剖，然后就调了超出预期的时间。但是之后提交一发就过了。

题目就是给你一堆树上的区间，你可以选择其中的 $k$ 个区间，要求是将这些区间都覆盖到点上后有一个点被覆盖了 $k$ 次，请最小化覆盖了的点覆盖次数 $w$ 的极差。

我们有一个 trick 就是将每一个区间所经过的点数先求出来，然后再排序区间，就可以使用双指针来解决极差最小化的相关问题。排完序后是容易得出一个序列的极差的，这样我们就可以得出许多个满足存在覆盖次数 $\ge k$ 的点这个条件的连续子区间。也就是说我们没有花费不必要的区间来满足极差最小了。

所以我们排完序后，使用双指针，然后按题意模拟，维护一个区间加，全局最大值的树链剖分即可。个人认为这还是算紫色树剖里面较为容易的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+10;
vector<int>e[N];
int n,m,k;
struct sn{
	int mx,tg;
}t[N<<4];
void pushdown(int p){
	if(t[p].tg){
		t[p<<1].tg+=t[p].tg;
		t[p<<1].mx+=t[p].tg;
		t[p<<1|1].tg+=t[p].tg;
		t[p<<1|1].mx+=t[p].tg;
		t[p].tg=0;
	}
	return;
}
void pushup(int p){
	t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx);
	return;
}
void update(int p,int ql,int qr,int l,int r,int upv){
	if(ql<=l&&r<=qr){
		t[p].tg+=upv;
		t[p].mx+=upv;
		return;
	}
	pushdown(p);
	int mid=(l+r)>>1;
	if(ql<=mid)
		update(p<<1,ql,qr,l,mid,upv);
	if(qr>mid)
		update(p<<1|1,ql,qr,mid+1,r,upv);
	pushup(p);
	return;
}
struct tn{
	int sz,dep,tp,son,id,fa;	
}a[N];
int dc;
void dfs1(int p,int fa){
	a[p].sz=1;
	a[p].fa=fa;
	a[p].dep=a[fa].dep+1;
	for(auto v:e[p])if(v^fa){
		dfs1(v,p);
		a[p].sz+=a[v].sz;
		if(!a[p].son||a[a[p].son].sz<a[v].sz)
			a[p].son=v;
	}
	return;
}
void dfs2(int p,int tp){
	a[p].tp=tp;
	a[p].id=++dc;
	if(a[p].son)
		dfs2(a[p].son,tp);
	for(auto v:e[p])if(v^a[p].fa&&v^a[p].son)
		dfs2(v,v);
	return;
}
void tupdate(int u,int v,int w){
	while(a[u].tp^a[v].tp){
		if(a[a[u].tp].dep<a[a[v].tp].dep)
			swap(u,v);
		update(1,a[a[u].tp].id,a[u].id,1,n,w);
		u=a[a[u].tp].fa;
	}
	if(a[u].dep>a[v].dep)
		swap(u,v);
	update(1,a[u].id,a[v].id,1,n,w);
	return;
}
int getdis(int u,int v){
	int res=0;
	while(a[u].tp^a[v].tp){
		if(a[a[u].tp].dep<a[a[v].tp].dep)
			swap(u,v);
		res+=a[u].id-a[a[u].tp].id+1;
		u=a[a[u].tp].fa;
	}
	if(a[u].dep>a[v].dep)
		swap(u,v);
	res+=a[v].dep-a[u].dep+1;
	return res;
}
struct jiaoyi{
	int u,v,w;
}jy[N];
bool operator<(jiaoyi x,jiaoyi y){
	return x.w<y.w;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1,0),
	dfs2(1,1);
	for(int i=1;i<=m;i++){
		cin>>jy[i].u>>jy[i].v;
		jy[i].w=getdis(jy[i].u,jy[i].v);
	}
	sort(jy+1,jy+m+1);
	int ans=2e9;
	for(int l=1,r=0;l<=m;l++){
		while(t[1].mx<k){
			++r;
			if(r>m) return cout<<ans,0;
			tupdate(jy[r].u,jy[r].v,1);
		}
		if(t[1].mx<k) break;
		ans=min(ans,jy[r].w-jy[l].w);
		tupdate(jy[l].u,jy[l].v,-1);
	}
	cout<<(ans==2e9?-1:ans);
	return 0;
}
```
