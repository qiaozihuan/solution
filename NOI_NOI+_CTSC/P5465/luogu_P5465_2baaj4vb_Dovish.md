首先观察到题目中每次询问都要求点到区间的最短路径之和，并且边权都为 1，还要点向区间连边。这其实提示我们这道题和图论的关系不大。

由于连边是紧贴着一个点向其前缀的一段后缀连边（我们不妨称 $i$ 和 $[L_i,i)$ 相连），我们可以挖掘出以下性质：

1. 若开始向左边走，是不可能再向右边走。

证明：不妨设路径为 $u\to v\to w$。那么如果 $u>v$ 且 $w>v$，$u$ 都可以一步到达 $w$。

2. 一开始最多向右边走一步。

证明：设 $u$ 右边所有点中，连边的区间的 $L$ 最小的点为 $v$。显然 $u$ 可以一步到 $v$。我们如果从 $v$ 再向后走一定是更劣的。


然后观察询问，这个形式一看就不好求，不妨换成 $\sum_{l\le y<x_i}dis(y,x_i)-\sum_{r<y<x_i}dis(y,x_i)$。

所以我们可以将边定向，只从右连向左。然后讨论一下第一步要不要跳到右边某个点就好了。

观察定向之后的最短路，一定是从右向左单调不减的。对于最短距离为 $s$ 的一段区间，我们可以根据其中 $L$ 最小的点找到最短距离为 $s+1$ 的区间。

这个每次向左拓展一个区间的做法让我们想到了倍增。但是直接做是没法的，因为每次拓展的区间都和上一次有关。显然这个信息是不独立的。

怎么办呢？我们考虑记录下一段区间 $L$ 最小的那个点而不是左端点。这样区间虽然重复了，但是这样维护倍增的转移就是对的了。而对于重复部分，我们也是可以简单地容斥掉的。

具体而言，我们设 $f_{u,i}$ 表示距离 $u$ 为 $2^i$ 的区间中 $L$ 最小的点，$v$ 表示 $f_{u,i-1}$。显然有：

$$f_{u,i}=f_{v,i-1}$$

类似地，我们记录 $g_{u,i}$ 表示距离其 $2^i$ 的区间中的左端点,记录 $h_{u,i}$ 为 $\sum_{g_{u,i}\le j<u}dis(j,u)$。

则有：

$$
g_{u,i}=g_{v,i-1}\\
h_{u,i}=h_{v,i-1}+h_{u,i-1}+(v-g_{v,i-1})2^{i-1}-(v-g_{u,i-1})(2^{i-1}+1)
$$

于是就做完了。

## code

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(register int i=a;i<=b;++i)
#define low(i,a,b) for(register int i=a;i>=b;--i)
#define edge(i,u) for(int i=head[u];i;i=e[i].next)
#define lc(u) tre[u].ls
#define rc(u) tre[u].rs
#define pii pair<int,int>
#define pdd pair<double,double>
#define mp(a,b) make_pair(a,b)
using namespace std;
const int N=3e5+10,inf=1e9;
struct vl
{
	int l,pos,val;//分别对应上文中的 g,f,h
}f[N][20];
int st[20][N];
int lg[N];
int max_right_l[N];
int L[N],n,q;
vector<int>input[N];
vector<int>back[N];
struct cmp{bool operator()(int x,int y){return (L[x]!=L[y])?(L[x]<L[y]):x<y;}};
int get(int x,int y)
{
	if(L[x]!=L[y])
	return L[x]<L[y]?x:y;
	return min(x,y);
}
void build_st()
{
	rep(i,2,n+1)
    lg[i]=lg[i>>1]+1;
    rep(i,1,n)st[0][i]=i;
	rep(w,1,19) 
	rep(i,1,n)
	st[w][i]=get(st[w-1][i],st[w-1][min(n,i+(1<<(w-1)))]);
}
int query(int l,int r)
{
    int g=lg[r-l+1];
    return get(st[g][l],st[g][r-(1<<g)+1]);
}
int getans(int to,int u)
{
	int res=0;
	int base=0;
	low(i,19,0)
	{
		if((i==0||f[u][i].l!=f[u][i-1].l)&&f[u][i].l>to)
		{
			res+=f[u][i].val+(u-f[u][i].l)*base;
			base+=(1<<i);
			res-=(f[u][i].pos-f[u][i].l)*(base+1);
			u=f[u][i].pos;
		}
	}
	res+=(u-to)*(base+1);
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	L[1]=1;
	rep(i,2,n)
	cin>>L[i];
	build_st();
	rep(i,1,n)
	{
		int to=query(L[i],i-1);
		if(i==1)to=1;
		f[i][0]={L[i],to,i-L[i]};
		rep(w,1,19)
		{
			int v=f[i][w-1].pos;
			f[i][w].pos=f[v][w-1].pos;
			f[i][w].l=f[v][w-1].l;
			f[i][w].val=f[v][w-1].val+(v-f[v][w-1].l)*(1<<w-1)+f[i][w-1].val-(v-f[i][w-1].l)*((1<<w-1)+1);
		}
		input[L[i]].push_back(i);
		back[i].push_back(i);
	}
	set<int,cmp>right;
	rep(i,1,n)
	{
		for(auto u:input[i])right.insert(u);
		for(auto u:back[i])right.erase(u);
		max_right_l[i]=*right.begin();
	}
	cin>>q;
	rep(i,1,q)
	{
		int l,r,x;
		cin>>l>>r>>x;
		int val=0,dis2=f[x][1].l,dis1=f[x][0].l;
		if(max_right_l[x]&&L[max_right_l[x]]<dis2)
		{
			int v=max_right_l[x];
			if(l>=dis2)val+=getans(l,x);
			else val+=getans(l,v)-(v-x)+dis1-l;
			if(r+1>=dis2)val-=getans(r+1,x);
			else val-=getans(r+1,v)-(v-x)+dis1-(r+1);
		}
		else val=getans(l,x)-getans(r+1,x);
		int GCD=__gcd(val,r-l+1);
		cout<<val/GCD<<"/"<<(r-l+1)/GCD<<'\n';
	}
	return 0;
}
```
