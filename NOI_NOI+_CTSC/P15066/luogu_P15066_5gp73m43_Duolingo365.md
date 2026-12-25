这里给一种比较麻烦但是很巧妙的做法。

### 一、观察性质

首先，我们能够观察到以下的性质：当固定右端点 $r$ 时，

- 左端点无论怎么取，都最多有 $O(\log n)$ 种取值，因为每次 $\gcd$ 变化时，至少要除以 $2$；
- 如果有多个左端点取值的 $\gcd$ 相同，最小的那个是最好的，因为当 $gcd$ 不变时，区间长度越大越好。

### 二、设计解法

对于这种“连续子序列内的连续子序列”题目，在线通常很困难，于是我们可以考虑离线。

从小到大扫描到右端点 $r$ 时，为了快速求出 $[l,r]$ 内的合法答案时，我们可以考虑动态维护 $ans_l$，表示左端点为 $l$ 时答案的最大值，$[l,r]$ 内的合法答案一定就包括（但不限于）$ans_l \sim ans_r$ 的最大值。

考虑如何动态维护 $ans_l$。根据之前的观察，只有当 $l$ 是同等 $\gcd$ 值时的最小左端点时才有效，所以我们没有必要把所有 $ans_l$ 都求出来，只需要维护那些关键的左端点即可（即 $\gcd$ 的变化点）。于是，我们对每个右端点 $r$，直接找之前的变化点进行更新（单点更新）。

查询时，如果把答案直接设为 $ans_l \sim ans_r$ 的最大值，你会发现这样是错的。为什么呢？假设 $l$ 到 $r$ 的第一个“关键点”的位置是 $pos$，那么这个式子实际上只准确统计了 $ans_{pos} \sim ans_r$ 的答案，$l$ 不一定会作为关键点被计入答案。解决方法也很简单，从 $l$ 开始到 $r$ 结束对 $\gcd$ 分段，像 $r$ 一样，再统计一次答案即可。

### 三、细节设计

如何求出这些关键点？注意到 $\gcd$ 是单调递减的，所以可以上二分，区间查询 $\gcd$ 每次找到最后一个保持不变的点，至于区间查询直接用 ST 表维护即可。

对于 $ans$ 的单点更新和区间查询，其实没必要用线段树，因为查询右端点单调不减，可以直接用后缀树状数组（前缀树状数组倒转下标）。

### 四、时间复杂度

ST 表预处理 $O(n \log n \log V)$，二分找关键点 $O(q \log n \log V)$，树状数组/线段树 $O(n \log^2 n)$，总计 $O((n+q)\log n \log V)$，可以通过全部测试点。

### 五、代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 200005
#define lowbit(x) (x&-x)
using namespace std;

int n,m,a[N],s[N],tree[N],st[N][18],lg[N],ans[N];
struct node
{
	int l,id;
};
vector<node> q[N];
void update(int x,int k)
{
	while (x<=n)
		tree[x]=max(tree[x],k),x+=lowbit(x);
}
int query(int x)
{
	int mx=0;
	while (x)
		mx=max(mx,tree[x]),x-=lowbit(x);
	return mx;
}
int query(int l,int r)
{
	int len=lg[r-l+1];
	return __gcd(st[l][len],st[r-(1<<len)+1][len]);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n >> m;
	lg[0]=-1;
	for (int i=1;i<=n;i++)
	{
		cin >> a[i];
		s[i]=s[i-1]+a[i];
		st[i][0]=a[i],lg[i]=lg[i>>1]+1;
	}
	for (int j=1;(1<<j)<=n;j++)
	{
		for (int i=1;i+(1<<j)-1<=n;i++)
			st[i][j]=__gcd(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	}
	int l,r;
	for (int i=1;i<=m;i++)
	{
		cin >> l >> r;
		q[r].push_back({l,i});
	}
	for (int i=1;i<=n;i++)
	{
		int now=i;
		while (now)
		{
			int l=1,r=now,t=query(now,i);
			while (l<=r)
			{
				int mid=(l+r)>>1;
				if (query(mid,i)==t) //二分找最后一个gcd值相同位置
					r=mid-1;
				else
					l=mid+1;
			}
			update(n-l+1,(s[i]-s[l-1])*t); //树状数组更新后缀最大值
			now=l-1;
		}
		for (auto x:q[i])
		{
			ans[x.id]=query(n-x.l+1),now=x.l; //先统计ans_l~ans_r的原始答案
			while (now<=i)
			{
				int l=now,r=i,t=query(x.l,now);
				while (l<=r)
				{
					int mid=(l+r)>>1;
					if (query(x.l,mid)==t)
						l=mid+1;
					else
						r=mid-1;
				}
				ans[x.id]=max(ans[x.id],(s[r]-s[x.l-1])*t); //额外更新以l为左端点的区间答案
				now=r+1;
			}
		}
	}
	for (int i=1;i<=m;i++) cout << ans[i] << '\n';
	return 0;
}
```
