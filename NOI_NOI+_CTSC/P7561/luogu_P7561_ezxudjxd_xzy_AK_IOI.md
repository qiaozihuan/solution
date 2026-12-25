#### 思路分析

来自 [sshwy](https://www.luogu.com.cn/user/42196) 的 K-D tree 解法。

我们先想一个暴力，我们枚举 $1\sim n$ 中的每一个 $i$，然后再枚举另外一个点，算其距离，并将它插入大根堆中，如果堆中元素数量 $>2k$，则即使弹出，这样我们就可以找出最近的 $k$ 对点，复杂度是 $\mathcal{O}(n^2 \log n)$ 的。

  发现考虑的是平面上的点对问题，考虑 K-D tree，具体地，我们在搜索到点 $i$ 的最近点对时做一个剪枝，当 K-D tree 上当前节点的矩形到 $i$ 的距离大于堆中最大值，当然要保证堆是满的，我们就可以不再递归，容易发现当矩形与 $i$ 不交时最近距离为 $\min(|x-x_l|,|x-x_r|)+\min(|y-y_l|,|y-y_r|)$，有一维交就减掉那一维即可。

时间复杂度未知，可以通过。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define G(x,k,b) (x*k+b)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=2.5e5+10;
const int inf=1e18;
const int mod=998244353;
struct point{
	int x,y;
}a[N];
struct node{
	int ls,rs;
	point x;
	int xl,xr,yl,yr;
	int sz; 
}tr[N<<2];
priority_queue<int>q;
int n,k;
int root,tot;
bool cmp1(point a,point b){
	if (a.x==b.x) return a.y<b.y;
	return a.x<b.x;
}
bool cmp2(point a,point b){
	if (a.y==b.y) return a.x<b.x;
	return a.y<b.y;
}
void pushup(int p){
	tr[p].xl=tr[p].xr=tr[p].x.x,tr[p].yl=tr[p].yr=tr[p].x.y;
	tr[p].xl=min(min(tr[p].xl,tr[tr[p].ls].xl),tr[tr[p].rs].xl);
	tr[p].xr=max(max(tr[p].xr,tr[tr[p].ls].xr),tr[tr[p].rs].xr);
	tr[p].yl=min(min(tr[p].yl,tr[tr[p].ls].yl),tr[tr[p].rs].yl);
	tr[p].yr=max(max(tr[p].yr,tr[tr[p].ls].yr),tr[tr[p].rs].yr);
	tr[p].sz=tr[tr[p].ls].sz+1+tr[tr[p].rs].sz;
}
void build(int &p,int l,int r,int k){
//	cout<<l<<' '<<r<<'\n';
	if (!p) tot++,p=tot;
	int mid=(l+r)>>1;
	if (!k) nth_element(a+l,a+mid,a+r+1,cmp1);
	else nth_element(a+l,a+mid,a+r+1,cmp2);
	tr[p].x=a[mid];
	if (mid-1>=l) build(tr[p].ls,l,mid-1,(k+1)%2);
	if (r>=mid+1) build(tr[p].rs,mid+1,r,(k+1)%2);
	pushup(p);
}
void query(int p,point x){
	if ((int)q.size()==2*k){
		int D=0;
		if (!(tr[p].xl<x.x && x.x<tr[p].xr)) 
		D+=min(labs(x.x-tr[p].xl),labs(x.x-tr[p].xr));
		if (!(tr[p].yl<x.y && x.y<tr[p].yr)) 
		D+=min(labs(x.y-tr[p].yl),labs(x.y-tr[p].yr));
		if (D>=(int)q.top()){
			return;
		}
	}
	if (tr[p].x.x!=x.x || tr[p].x.y!=x.y){
		q.push(labs(x.x-tr[p].x.x)+labs(x.y-tr[p].x.y));
		if ((int)q.size()>2*k) q.pop();
	}
	if (tr[p].ls) query(tr[p].ls,x);
	if (tr[p].rs) query(tr[p].rs,x);
}
signed main(){
//	freopen("exhibition.in","r",stdin);
//	freopen("exhibition.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	F(i,1,n) cin>>a[i].x>>a[i].y;
	tr[0].xl=tr[0].yl=inf,tr[0].xr=tr[0].yr=-inf;
	build(root,1,n,0);
	F(i,1,n){
		query(1,{a[i].x,a[i].y});
	}
	vector<int>ans;
	F(i,1,2*k){
		int d=q.top();q.pop();
		if (i&1) ans.pu(d);
	} 
	R(i,k-1,0) cout<<ans[i]<<'\n';
	return 0;
}
```
