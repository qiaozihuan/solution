题意：有 $n$ 天，每天可以选择跑步或者不跑步，若跑步能量会减少 $d$（能量中途可以为负）。不能连续跑超过 $k$ 天。有 $m$ 个任务：如果在 $[L,R]$ 天连续跑步，那么就会得到 $v$ 个能量。求最后能量最大值。

暴力 DP：设 $f_{i,j}$ 表示到第 $i$ 天，$j$ 到 $i$ 天都打卡，$j-1$ 天不打卡的最大能量（特别地，$j=i+1$ 表示第 $i$ 天休息）。则 $f_{i,j}=f_{i-1,j};f_{i,i+1}=\max\{f_{i-1,\{1,2,\cdots,i\}}\}$，同时加上任务的贡献（前缀和一下，不然复杂度有亿点点大）。这里就可以拿到 $\Theta(n^2)$ 的 36pts 啦！

发现式子很像可以线段树优化的，具体地，如果想求 $f_{i,\{1,2,\cdots,i+1\}}$，现在已经得到了 $i-1$ 的 $f$：

0. 继承（啥也不用做）
1. 赋值 $f_{i,i+1}$
2. 对全局（1 到 $i$）减 $d$
3. 对于任务提供的能量区间加
4. 对于打卡超过 $k$ 天的状态赋值 `-inf`

然后就可以 $(n+m)\log n$ 56pts 啦！

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 10;

vector<pair<int,int> >g[N];

struct node
{
	int mx, add, zero;
}st[N*4];
inline void jia(int p, int x){st[p].add += x;st[p].mx += x;}
inline void Zero(int p){st[p].mx = -1e18;st[p].add = 0;st[p].zero = 1;}
inline void upd(int p){st[p].mx = max(st[p*2].mx,st[p*2+1].mx);}
inline void spd(int p)
{
	if(st[p].zero) Zero(p*2),Zero(p*2+1);
	st[p].zero = 0;
	jia(p*2,st[p].add);jia(p*2+1,st[p].add);
	st[p].add = 0;
}
void build(int p, int L, int R)
{
	st[p].mx = -1e18;st[p].add = st[p].zero = 0;
	if(L==R) return;
	int mid = L + R >> 1;
	build(p*2,L,mid);build(p*2+1,mid+1,R); 
}
void add(int p, int l, int r, int L, int R, int x)
{
//	for(int i=l;i<=r;i++)
//		st[i].mx += x;
	if(l<=L&&R<=r) return jia(p,x), void();
	int mid = L + R >> 1;
	spd(p);
	if(l<=mid) add(p*2,l,r,L,mid,x);
	if(mid<r) add(p*2+1,l,r,mid+1,R,x);
	upd(p);
} 
void ze(int p, int l, int r, int L, int R)
{
//	for(int i=l;i<=r;i++) st[i].mx = -1e18;
	if(l<=L&&R<=r) return Zero(p), void();
	int mid = L + R >> 1;
	spd(p);
	if(l<=mid) ze(p*2,l,r,L,mid);
	if(mid<r) ze(p*2+1,l,r,mid+1,R);
	upd(p);
} 
int ask(int p, int l, int r, int L, int R)
{
//	int ans = -1e18;
//	for(int i=l;i<=r;i++) ans = max(ans,st[i].mx);
//	return ans;
	if(l<=L&&R<=r) return st[p].mx;
	int mid = L + R >> 1;
	spd(p);
	if(l>mid) return ask(p*2+1,l,r,mid+1,R);
	if(mid>=r) return ask(p*2,l,r,L,mid);
	return max(ask(p*2,l,r,L,mid),ask(p*2+1,l,r,mid+1,R));
}

int Main()
{
	int n, m, k, d, i;
	cin>>n>>m>>k>>d;
	for(i=1;i<=n;i++) g[i].clear();
	while(m--)
	{
		int x, y, v;
		cin>>x>>y>>v;
		g[x].emplace_back(y,v);
	}
	build(1,1,n+1);
	add(1,1,1,1,n+1,1e18);
	for(i=1;i<=n;i++)
	{
		int x = ask(1,1,i,1,n+1);
		add(1,i+1,i+1,1,n+1,(int)1e18+x);
		add(1,1,i,1,n+1,-d);
		for(auto j:g[i])
			add(1,1,i-j.first+1,1,n+1,j.second);
		if(i>k) ze(1,1,i-k,1,n+1);
	}
	cout<<ask(1,1,n+1,1,n+1)<<'\n';
	return 0;
}

signed main()
{
	int c, t;
	cin>>c>>t;
	while(t--) Main();
	return 0;
} 
```

进一步，发现 $m$ 很小，所以有用的点很少。具体地，由每个任务的端点截得的一些区间要么选或不选。

端点截区间的套路是把每个线段的左端点和右端点加一离散化到数组 $x$，则 $[x_i,x_{i+1})$ 是一个基本区间。

其实在刚刚 56pts 的代码上改改就行了，主要改了这几处：

- 离散化（废话）
- 减的 $d$ 还要乘上区间的长度
- 对于跑步超过 $k$ 天的要二分找端点赋值 `-inf`

然后就 $\Theta(m\log m)$ 完结散花！

常数由亿点点大的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 10;

vector<pair<int,int> >g[N*2];

struct node
{
	int mx, add, zero;
}st[N*8];
inline void jia(int p, int x){st[p].add += x;st[p].mx += x;}
inline void Zero(int p){st[p].mx = -1e18;st[p].add = 0;st[p].zero = 1;}
inline void upd(int p){st[p].mx = max(st[p*2].mx,st[p*2+1].mx);}
inline void spd(int p)
{
	if(st[p].zero) Zero(p*2),Zero(p*2+1);
	st[p].zero = 0;
	jia(p*2,st[p].add);jia(p*2+1,st[p].add);
	st[p].add = 0;
}
void build(int p, int L, int R)
{
	st[p].mx = -1e18;st[p].add = st[p].zero = 0;
	if(L==R) return;
	int mid = L + R >> 1;
	build(p*2,L,mid);build(p*2+1,mid+1,R); 
}
void add(int p, int l, int r, int L, int R, int x)
{
	if(l<=L&&R<=r) return jia(p,x), void();
	int mid = L + R >> 1;
	spd(p);
	if(l<=mid) add(p*2,l,r,L,mid,x);
	if(mid<r) add(p*2+1,l,r,mid+1,R,x);
	upd(p);
} 
void ze(int p, int l, int r, int L, int R)
{
	if(l<=L&&R<=r) return Zero(p), void();
	int mid = L + R >> 1;
	spd(p);
	if(l<=mid) ze(p*2,l,r,L,mid);
	if(mid<r) ze(p*2+1,l,r,mid+1,R);
	upd(p);
} 
int ask(int p, int l, int r, int L, int R)
{
	if(l<=L&&R<=r) return st[p].mx;
	int mid = L + R >> 1;
	spd(p);
	if(l>mid) return ask(p*2+1,l,r,mid+1,R);
	if(mid>=r) return ask(p*2,l,r,L,mid);
	return max(ask(p*2,l,r,L,mid),ask(p*2+1,l,r,mid+1,R));
}

int n, x[N], y[N], v[N], t[N*2], cur;

int pos(int x){return lower_bound(&t[1],&t[n]+1,x) - t;}

int Main()
{
	int m, k, d, i;
	cin>>n>>m>>k>>d;
	cur = 0;
	for(i=1;i<=m;i++)
	{
		cin>>x[i]>>y[i]>>v[i];
		y[i] = x[i] - y[i] + 1;
		t[++cur] = x[i] + 1, t[++cur] = y[i];
	}
//	for(i=1;i<=n+1;i++) t[i] = i;n++;
	sort(&t[1],&t[cur]+1);
	n = unique(&t[1],&t[cur]+1) - t - 1;
	for(i=1;i<=n;i++) g[i].clear();//用 i 表示区间 t[i]~t[i+1]-1，实际上只有 n-1 个区间 
	for(i=1;i<=m;i++)
		g[pos(x[i]+1)-1].emplace_back(pos(y[i]),v[i]);
	build(1,1,n);
	add(1,1,1,1,n,1e18);
	for(i=1;i<n;i++)
	{
		int x = ask(1,1,i,1,n);
		add(1,i+1,i+1,1,n,(int)1e18+x);
		add(1,1,i,1,n,-d*(t[i+1]-t[i]));
		for(auto j:g[i])
			add(1,1,j.first,1,n,j.second);
		if(t[i+1]-t[1]>k)
		{
			int l = 1, r = i, mid;
			while(l < r)
			{
				mid = l + r + 1 >> 1;
				if(t[i+1]-t[mid]>k) l = mid;
				else r = mid - 1;
			}
			ze(1,1,l,1,n);
		}
	}
	cout<<ask(1,1,n,1,n)<<'\n';
	return 0;
}

signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0); 
	int c, t;
	cin>>c>>t;
	while(t--) Main();
	return 0;
} 
```

后言：

- 考场上我把第二维 $j$ 想成了连续的天数，所以看不出线段树优化，ImSB
- 调试的时候可以把离散化数组改成 1 到 $n+1$
- 这题算个水蓝（个人感觉），56pts 已经很线段树优化的板，还有对于区间的离散化，我因为离散化写的时候卡了好久，其它还算顺利。我觉得降绿也不算稀奇
- 感觉这题思维难度还好
