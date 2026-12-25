# P10833 题解

## Des

给定序列 $a_n$，求这序列 **保值区间** 的个数。

其中，区间 $[l,r]$ 被称为保值区间，当且仅当 $a_l,\dots ,a_r$ 是 $1,\dots,r-l+1$ 的一个排列。

## Sol

### Part 1

首先考虑一个结论：保值区间的数量不多。

我们考虑保值区间的一个必要条件，即 $\max\limits_{i=l}^r a_i = r-l+1$ 且 $1\in \{a_i\mid i\in [l,r]\}$ 且 $\forall i,j\in [l,r]$，若 $i\ne j$ 则必有 $a_i\ne a_j$。

我们考虑由后两个性质进行问题简化，即通过找到前后出现 $1$ 的位置来划分区间。

对于一个位置 $i$，我们设它前面一个 $1$ 在 $x$，后面一个在 $y$，那么，它的保值区间有可能且仅有可能在 $(i,i+\max\limits_{j=i}^y a_j -1)$ 和 $(i-\max\limits_{j=x}^i a_j+1, i)$。也就是说，一个位置最多有两个以它为端点的保值区间。这样就证明了区间个数只有 $2n$ 个。

### Part 2

现在，我们不妨先考虑给定一个区间 $[l,r]$，我们如何判断它是否为保值区间？

因为保值区间要求序列是一个 $1,\dots,r-l+1$ 的排列，故这里容易想到 $\text{mex}$。

> $\text{mex}(l,r)$ 的定义为区间 $[l,r]$ 中最小的正整数 $x$ 使得 $x\not \in \{a_i\mid i\in [l,r]\}$。

因此，区间 $[l,r]$ 为保值区间的充分必要条件为 $\text{mex}(l,r) = r-l+2$。

### Part 3

但是区间求 $\text{mex}$ 是一件很困难的事情，但求一个前缀的 $\text{mex}$ 则较为简单，因此，我们考虑离线下来这 $2n$ 个区间然后扫描线判断。

具体的，我们先求出 $1\sim n$ 的 $\text{mex}$ 并放入线段树中，并提前预处理出来 $nxt_i$ 表示下一个 $a_i$ 在哪个地方，然后扫描线处理。

于是，当我们处理完了左端点为 $1$ 的区间的时候，发现第一个数已经不会也不应该对后面的区间产生影响，因此我们在 $\text{mex}$ 中应该消除第一个数的影响。也就是说区间 $[i,nxt_i)$ 的 $\text{mex}$ 最大最大也只能到 $a_i$ 了，因为 $a_i$ 在这些地方是没有的。故我们只需要每次处理完当前扫描到的 $i$ 的区间之后在线段树上对 $[i,nxt_i)$ 关于 $a_i$ 取 $\min$ 即可。

### Part 4

```cpp
using namespace std;
const int INF = 0x3f3f3f3f;
const int N = 1e6 + 10;

int n, a[N], nxt[N], lst[N], mex[N], ans;
bool vis[N];

vector<int> range[N];
inline void add(int l,int r){ if(l >= 1 && r <= n)	range[l].pb(r); }

int minn[N<<2], tag[N<<2];
inline void push_up(int p){ minn[p] = min(minn[p<<1], minn[p<<1|1]); }
inline void change(int p,int k){ minn[p] = min(minn[p], k), tag[p] = min(tag[p], k); }
inline void push_down(int p){ change(p<<1, tag[p]), change(p<<1|1, tag[p]), tag[p] = INF; }
void build(int p,int l,int r){
	tag[p] = INF;
	if(l == r)	return minn[p] = mex[l], void();
	int mid = l+r>>1;
	build(p<<1, l, mid), build(p<<1|1, mid+1, r);
	push_up(p);
}
void update(int p,int l,int r,int left,int right,int k){
	if(left <= l && r <= right)	return change(p, k);
	int mid = l+r>>1; push_down(p);
	if(left <= mid)	update(p<<1, l, mid, left, right, k);
	if(right > mid)	update(p<<1|1, mid+1, r, left, right, k);
	push_up(p);
}
int query(int p,int l,int r,int x){
	if(l == r)	return minn[p];
	push_down(p); int mid = l+r>>1;
	if(x <= mid)	return query(p<<1, l, mid, x);
	else	return query(p<<1|1, mid+1, r, x);
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)   cin>>a[i], lst[i] = n+1;
	for(int i=n;i;--i)  nxt[i] = lst[a[i]], lst[a[i]] = i;
	int tmp = 1;
	for(int i=1;i<=n;++i){
		vis[a[i]] = true;
		while(vis[tmp])   ++tmp;
		mex[i] = tmp;
	}
	a[0] = a[n+1] = 1;
	for(int i=1;i<=n;++i)
		if(a[i] == 1){
			int mx = 0;
			for(int j=i;a[j]!=1||j==i;--j)	mx = max(mx, a[j]), add(j, j+mx-1);
		}
	for(int i=n;i;--i)
		if(a[i] == 1){
			int mx = 0;
			for(int j=i+1;a[j]!=1;++j)	mx = max(mx, a[j]), add(j-mx+1, j);
		}
	build(1, 1, n);
	for(int l=1;l<=n;++l){
		for(int r : range[l])
			if(query(1, 1, n, r) == r-l+2)	++ans;
		update(1, 1, n, l, nxt[l]-1, a[l]);
	}
	cout<<ans<<endl;
	return 0;
}
```
