二进制分组加主席树做法。（在线算法）

曼哈顿距离先转切比雪夫距离：

每个位置 $i$ 对应平面上的点：

$$
X_i=i+a_i, Y_i=i-a_i
$$

其中 $Y$ 的值域是 $[-V,V]$，记得偏移。

`Query x y` 就等价于统计落在下面矩形内的点数：
$$
[X_x-y,\ X_x+y]\times[Y_x-y,\ Y_x+y]
$$

问题变成动态维护点集，查询矩形内点数。

二进制分组，第 $k$ 个组的大小为 $2^k$ 或 $0$。每插入一个点，先单独成组，然后不断与相邻等大小的组合并。每个组内部：按 $X$ 排序，对 $Y$ 建主席树。

这样每个点最多被合并 $O(\log n)$ 次。

主席树第 $i$ 个版本表示前 $i$ 个点的 $Y$ 值分布。

时空复杂度都是 $O((n+m)\log^2(n+m))$。

:::info[Code]{open}
```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
const int N=1e5+5;
const int inf=2e9;
int n,m;
array<int,N> a;
struct node{
	int l,r,v;
};
array<node,N*1000> tr;
int tot;
void insert(int& p1,int p2,int l,int r,int x){
	p1=++tot;
	tr[p1]=tr[p2];
	tr[p1].v++;
	if(l==r)	return;
	int mid=l+r>>1;
	if(x<=mid)	insert(tr[p1].l,tr[p2].l,l,mid,x);
	else	insert(tr[p1].r,tr[p2].r,mid+1,r,x);
	return;
}
int query(int p1,int p2,int l,int r,int x,int y){
	if(r<x||l>y)	return 0;
	if(x<=l&&r<=y)	return tr[p2].v-tr[p1].v;
	int mid=l+r>>1;
	int res=0;
	res+=query(tr[p1].l,tr[p2].l,l,mid,x,y);
	res+=query(tr[p1].r,tr[p2].r,mid+1,r,x,y);
	return res;
}
struct group{
	vector<int> rt;
	vector<pair<int,int> > p;
};
array<group,20> g;
int cnt;
void rebuild(int idx){
	g[idx].rt.clear();
	int sz=g[idx].p.size();
	if(sz==0)	return;
	g[idx].rt.push_back(0);
	for(int i=0;i<sz;i++){
		int pre=g[idx].rt.back(),nw=0;
		int y=g[idx].p[i].second+N;
		y=min(y,N*2),y=max(1,y);
		insert(nw,pre,1,N*2,y);
		g[idx].rt.push_back(nw);
	}
	return;
}
void add(int x,int y){
	int X=x+y,Y=x-y;
	g[++cnt].p.push_back(make_pair(X,Y));
	rebuild(cnt);
	while(cnt>1&&g[cnt].p.size()==g[cnt-1].p.size()){
		for(auto p:g[cnt].p)
			g[cnt-1].p.push_back(p);
		g[cnt].rt.clear();
		g[cnt].p.clear();
		sort(g[cnt-1].p.begin(),g[cnt-1].p.end());
		rebuild(cnt-1);
		cnt--;
	}
	return;
}
int qry(int x,int y,int k){
	int X=x+y,Y=x-y;
	int xmn=X-k,xmx=X+k;
	int ymn=Y-k,ymx=Y+k;
	ymn+=N,ymx+=N;
	ymn=min(ymn,N*2),ymn=max(1,ymn);
	ymx=min(ymx,N*2),ymx=max(1,ymx);
	int res=0;
	for(int i=1;i<=cnt;i++){
		if(g[i].p.empty())	continue;
		int l=lower_bound(g[i].p.begin(),g[i].p.end(),make_pair(xmn,-inf))-g[i].p.begin();
		int r=upper_bound(g[i].p.begin(),g[i].p.end(),make_pair(xmx,inf))-g[i].p.begin();
		if(l>=r)	continue;
		res+=query(g[i].rt[l],g[i].rt[r],1,N*2,ymn,ymx);
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	m=min(m,100000);
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=n;i++)
		add(i,a[i]);
	while(m--){
		string op;
		int x,y;
		cin>>op>>x>>y;
		if(op=="Query"){
			cout<<qry(x,a[x],y)<<endl;
		}
		if(op=="Modify"){
			a[x]=y;
			add(x,a[x]);
		}
	}
	return 0;
}

/*
3 5
2 4 3
Query 2 2
Modify 1 3
Query 2 2
Modify 1 2
Query 1 1
*/
```

:::

后记：至于为什么写这篇题解，除了题解区确实没有这种做法外，还有一个重要原因是万恶的 Windows 让我模拟赛挂分了/ll。

由于空间太大，我在 `return 0;` 前加了 `while(1);` 用任务管理器测空间，结果忘删了。（可能只有我这么唐吧）
