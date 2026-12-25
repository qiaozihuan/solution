## 前言

某位神秘男子的模拟赛，~~是我唯一会做的题，但是没过~~。

做题的时候大脑自动忘记 $\sum k_i \le 10^6$ 了，我是个笨蛋。

## 正文

首先，这种确定顺序的问题通常都是拓扑序来做。我们考虑按题目的要求建图，对于每一个有效的勘测，我们把经过的所有矿脉前后依次连边，即 $s_{i-1}$ 向 $s_{i}$ 连一条有向边，并且记录下最后遇到的矿脉为 $lst$。

同时，容易发现，对于一次勘探操作，如果我们没有访问到某一个矿脉，并且这条矿脉是**能够**被钻井采集，那么这意味着这条矿脉的深度至少大于最后遇到的矿脉 $lst$，我们把 $lst$ 向其连边。

这样我们就满足了题目的约束条件，做一个拓扑排序求出退队时间，然后再按时间排序得到答案即可，暴力做是 $O(nm)$ 的。

由于 $x_i$ 单调，我们发现每一条矿脉 $t$ 能够转移到的矿井是一段区间 $[l,r]$。所以这个区间内所有**不包含** $t$ 的所有矿井的 $lst_i$ 都能够连向 $t$，考虑二分出 $[l,r]$，并且把所有包含 $t$ 的矿井抛开。此时能连边的区间一定是若干区间被若干断点分块，这些断点就是包含 $t$ 的矿井，由于 $\sum k_i \le 10^6$ 所以这些断区间的总量也在 $10^6$ 量级，线段树优化建图即可搞定。

也就是说我们只需要支持区间向某个点连边就可以了，维护一颗出树然后再做拓扑排序，时间复杂度 $O((n+\sum{k_i}) \log m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,inf=1e9;
struct Point{
	int l,r;
}a[N],ans[N];
int n,m,in[N<<3],b[N],vis[N],d[N],pos[N<<3],tim[N<<3],cnt,tot,cd;
int rnk[N];
vector <int> e[N<<3],col[N];
void addedge(int u,int v){
	e[u].push_back(v);in[v]++;
}
void build(int x,int l,int r){
	pos[x]=++tot;
	if(l==r){
		addedge(rnk[l]+n,pos[x]);
		return;
	}int mid=(l+r)>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
	addedge(pos[x<<1],pos[x]),addedge(pos[x<<1|1],pos[x]);
}
void change(int x,int l,int r,int s,int t,int pid){
	if(s>t)return;
	if(l>=s&&r<=t){
		addedge(pos[x],pid);
		return;
	}int mid=(l+r)>>1;
	if(s<=mid)change(x<<1,l,mid,s,t,pid);
	if(t>mid)change(x<<1|1,mid+1,r,s,t,pid);
}queue <int> q;
bool cmp(Point x,Point y){
	return x.l<y.l;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i=1;i<=n;i++)cin>>a[i].l>>a[i].r,vis[i]=i;
	cin >> m;
	for(int i=1,x,y,len;i<=m;i++){
		cin>>x>>len;
		b[i]=x;
		int lst=0;
		for(int j=1;j<=len;j++){
			cin>>y;
			addedge(y,i+n);
			if(lst)addedge(lst,y);
			lst=y;
			col[y].push_back(i);
		}
	}
	vector<pair<int,int>> lsh;
	for(int i=1;i<=m;i++)lsh.push_back({b[i],i});
	sort(lsh.begin(),lsh.end());
	for(int i=0;i<m;i++)rnk[i+1]=lsh[i].second;
	tot=n+m;
	build(1,1,m);
	for(int i=1;i<=n;i++){
		int x=lower_bound(lsh.begin(),lsh.end(),make_pair(a[i].l,0))-lsh.begin()+1;
		int y=upper_bound(lsh.begin(),lsh.end(),make_pair(a[i].r,inf))-lsh.begin();
		if(x>y)continue;
		for(int &j:col[i])j=lower_bound(lsh.begin(),lsh.end(),make_pair(b[j],j))-lsh.begin()+1;
		sort(col[i].begin(),col[i].end());
		for(int j=0;j<col[i].size();j++){
			if(col[i][j]==x){
				x++;continue;
			}
			change(1,1,m,x,col[i][j]-1,i);
			x=col[i][j]+1;
		}
		if(x<=y)change(1,1,m,x,y,i);
	}
	for(int i=1;i<=tot;i++)if(!in[i])q.push(i);
	while(!q.empty()){
		int u=q.front();q.pop();
		if(u<=n)tim[u]=++cnt;
		for(int v:e[u]){
			in[v]--;
			if(!in[v])q.push(v);
		}
	}
	for(int i=1;i<=n;i++)ans[i]={tim[i],i};
	sort(ans+1,ans+n+1,cmp);
	for(int i=1;i<=n;i++)cout<<ans[i].r<<" ";
	return 0;
}//我是笨蛋~ 
```
