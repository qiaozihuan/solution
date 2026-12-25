提供一种线段树解法。
* 有 $N$ 个货物。
* 有 2 个栈（Stack）。
* 希望第 $i$ 个货物在时刻 $A_i$ 被堆叠在其中某一个栈的栈顶，并在时刻 $B_i$ 从该栈的栈顶被取出。
* 问满足条件的堆叠方案共有多少种？
* $N \le 10^6$

## 做法

什么时候两个货物冲突？区间相交。

考虑相交区间连边，做二分图判定，$ans=2^{cnt}$，得到了一个 $O(n^2)$ 的做法。

对联通块分开考虑。

点数 $O(N)$，边数 $O(N^2)$，如果检查所有的边就会 TLE。

检查所有的边是没有必要的，指向已访问过顶点的边根本不需要查看。

因此我们希望在访问一个节点后，给它连的边都删掉。

但是，如果一条一条地删除边，复杂度仍为 $O(N^2)$。需要批量删除边。

考虑与每个区间相邻的区间是怎样的区间？

设当前区间为 $[L, R]$：

  * 在 $L$ 之前开始、并在 $[L, R]$ 之间结束的区间；
  * 在 $[L, R]$ 之间开始、并在 $R$ 之后结束的区间。
* 两者对称，只需考虑其中一种情况。

考虑线段树。

令 $C_{R_i} = L_i$。

则在 $[L_i,R_i]$ 里查一个最小值容易找到相邻区间。

bfs 一旦访问过就直接删掉，避免重复染色，设为 INF 即可。

另一边是对称的。

最后再用栈来检验染色方案合法性。
```cpp
const int N  =2e6+5;

int n ,a[N],b[N];

struct node{
	int mn=INF,mnid=-1;
	friend node operator + (const node &a,const node & b)
	{
		node c;c.mn = min(a.mn,b.mn);
		if (a.mn == c.mn) c.mnid = a.mnid;
		if (b.mn == c.mn) c.mnid = b.mnid;
		return c;
	}
};
struct segment{
    vct<node> t;
    segment(int n_ = N):t(n_*4){}
	void mdf(int k ,int l,int r,int x,int v)
	{
		if (x > r || x < l ) return ;
		if (l == r) return t[k] = {v,l},void();
		int mid = l + r >> 1;
		mdf(k<<1,l,mid,x,v);mdf(k<<1|1,mid+1,r,x,v);
		t[k] = (t[k<<1] + t[k<<1|1]);
	}
	node query(int k,int l,int r,int x,int y)
	{
		if (x > r || y < l) return {INF,-1};
		if (x <= l && r <= y) return t[k];
		int mid = l + r >> 1;
		return query(k<<1,l,mid,x,y)+query(k<<1|1,mid+1,r,x,y);
	}
}seg1,seg2;

int col[N];
int cnt ;
void dfs(int l,int r,int c)
{
	col[l] = col[r] = c;
	// cout << l << ' '  << r << ' ' <<c << ' ' << cnt << endl;
	node t;
	t = seg1.query(1,1,n,l,r);
	while (t.mn < l)
	{
		auto L = t.mn,R = t.mnid;
		seg1.mdf(1,1,n,R,INF);
		seg2.mdf(1,1,n,L,INF);
		dfs(L,R,3 - c);
		t = seg1.query(1,1,n,l,r);
	}
	t = seg2.query(1,1,n,l , r);
	
	while (-t.mn > r)
	{
		auto L = t.mnid,R = -t.mn;
		seg1.mdf(1,1,n,R,INF);
		seg2.mdf(1,1,n,L,INF);
		dfs(L,R,3- c);
		t = seg2.query(1,1,n,l,r);
	}
}

void solvemain()
{
	cin >> n;
	n *= 2;
	vector<int > p(n + 2);
	vector<int > ls;
	rep(i,1,n / 2)
	{
		cin >> a[i] >> b[i]; ls.pb(a[i]),ls.pb(b[i]);

	}
	sort(all(ls));
	auto find = [&](int x)
	{
		return lower_bound(all(ls),x) - ls.begin() + 1;
	};
	rep(i,1,n / 2)
	{
		a[i] = find(a[i]),b[i] = find(b[i]);
		p[b[i]] = a[i];
		seg1.mdf(1,1,n,b[i],a[i]);
		seg2.mdf(1,1,n,a[i],-b[i]);
	}	
	rep(i,1,n / 2)
	{
		if (col[a[i]] == 0)
		{
			seg1.mdf(1,1,n,b[i],INF);
			seg2.mdf(1,1,n,a[i],INF);
			dfs(a[i],b[i ] , 1);
			cnt ++ ; 	
		}
	}
	
	// [a[i],b[i]]
	vector<int> sta[3];
	for (int i = 1;i <= n; i ++ ) 
	{
		if (p[i])
		{
			if(sta[col[i]].size() == 0 || sta[col[i]].back() != p[i]) {
				cout << 0 << endl;return ;
			}
			else sta[col[i]].pop_back();
		}
		else sta[col[i]].pb(i);
	}
	const int mod = 1e9 + 7;
	ll res=  1;
	for (int i = 1;i <= cnt;i ++ )
		res = res * 2 % mod;
	cout << res << endl;
}

```
