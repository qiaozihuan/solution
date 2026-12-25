## 题意简述

定义 $x$ 为一个数组的“绝对众数”当且仅当 $x$ 在数组内的的出现次数大于其它所有数的出现次数。给定 $\{a_n\}(a_i \in \{0,1,2,3\})$，对 $v \in \{0,1,2,3\}$，求出最长的绝对众数是 $x$ 的 $\{a_n\}$ 的子串的长度，或判断不存在。

$n \le 10^5$。

## 思路

我们考虑 $v = 0$ 的情况。记前缀和数组 $p_{i,x} = \sum_{j=1}^i [a_j = x]$，则 $0$ 在 $[l,r]$ 内是绝对众数等价于 $p_{r,0} - p_{l-1,0} > p_{r,i} - p_{l-1,i}(i \in \{1,2,3\})$。将其变形得到 $p_{r,0} - p_{r,i} > p_{l-1,0} - p_{l-1,i}$。

左右两边分别只和 $r$ 和 $l-1$ 有关，这就是一个三维偏序问题。不妨设 $s_{i,x} = p_{i,0} - p_{i,x}$。枚举所有 $r$，只需要求出最小的满足上式的 $l - 1$。我们将所有下标 $i(i \in [0,n])$ 按 $s_{i,0}$ 排序。我们同时处理 $s_{i,0}$ 相同的下标，它只能和下标更小的部分产生贡献。$s_{i,1}$ 和 $s_{i,2}$ 离散化后可以使用二维树状数组维护前缀最小值。查询完毕后动态添加这些下标的贡献即可。

对于 $v \in \{1,2,3\}$ 做法相同。时空复杂度 $O(n \log^2 n)$，可以通过。也可以写 CDQ 分治或 bitset 等其它三维偏序做法。

## 代码

```cpp
#include<bits/stdc++.h>
#include<cassert>
using namespace std;
using i64 = long long;
int n,m,k;
struct Fenwick
{
	unordered_map<i64,int> mp;
	i64 encode(int x,int y)
	{
		return (i64)(x - 1) * k + y;
	}
	int tree[28900007];
	int cur;
	void clear()
	{
		unordered_map<i64,int>().swap(mp);
		cur = 0;
	}
	void chkmin(int x,int y,int d)
	{
		for(int i=x;i<=m;i+=i&-i)
			for(int j=y;j<=k;j+=j&-j)
			{
				if(mp.find(encode(i,j))!=mp.end())
					tree[mp[encode(i,j)]] = min(tree[mp[encode(i,j)]],d);
				else
				{
					tree[++cur] = d;
					mp[encode(i,j)] = cur;
				}
			}
	}
	int premin(int x,int y)
	{
		int ans = 0x3f3f3f3f;
		for(int i=x;i;i-=i&-i)
			for(int j=y;j;j-=j&-j)
				if(mp.find(encode(i,j))!=mp.end())
					ans = min(ans,tree[mp[encode(i,j)]]);
		return ans;
	}
}t;
int pre[100007][4];
struct node
{
    int a,b,c,idx;
    node(int _a=0,int _b=0,int _c=0,int id=0):a(_a),b(_b),c(_c),idx(id){}
    bool operator<(const node& oth) const
    {
    	return a < oth.a;
	}
}a[100007];
int val[100007];
int solve()
{
	int ans = 0;
	for(int i=0;i<=n;i++) // 离散化
		val[i+1] = a[i].b;
	sort(val+1,val+n+2);
	m = unique(val+1,val+n+2) - val - 1;
	for(int i=0;i<=n;i++)
		a[i].b = lower_bound(val+1,val+m+1,a[i].b) - val;
	for(int i=0;i<=n;i++)
		val[i+1] = a[i].c;
	sort(val+1,val+n+2);
	k = unique(val+1,val+n+2) - val - 1;
	for(int i=0;i<=n;i++)
		a[i].c = lower_bound(val+1,val+k+1,a[i].c) - val;
	sort(a,a+n+1);
	t.clear();
	for(int i=0,j;i<=n;i++)
	{
		j = i;
		while(j<n&&a[j+1].a==a[i].a) // 同时处理相同的 a
			j++;
		for(int id=i;id<=j;id++)
			ans = max(ans,a[id].idx-t.premin(a[id].b-1,a[id].c-1));
		for(int id=i;id<=j;id++)
			t.chkmin(a[id].b,a[id].c,a[id].idx);
		i = j;
	}
	return ans;
}
signed main()
{
    cin.tie(nullptr);
    cout.tie(nullptr);
    ios::sync_with_stdio(false);
    cin>>n;
    for(int i=1,x;i<=n;i++)
    {
        cin>>x;
        for(int j=0;j<=3;j++)
            pre[i][j] = pre[i-1][j] + (j == x);
    }
    for(int i=0;i<=n;i++)
    {
    	a[i].a = pre[i][0] - pre[i][1];
    	a[i].b = pre[i][0] - pre[i][2];
    	a[i].c = pre[i][0] - pre[i][3];
    	a[i].idx = i;
	}
	cout<<solve()<<' '; // v = 0
	for(int i=0;i<=n;i++)
    {
    	a[i].a = pre[i][1] - pre[i][0];
    	a[i].b = pre[i][1] - pre[i][2];
    	a[i].c = pre[i][1] - pre[i][3];
    	a[i].idx = i;
	}
	cout<<solve()<<' '; // v = 1
	for(int i=0;i<=n;i++)
    {
    	a[i].a = pre[i][2] - pre[i][0];
    	a[i].b = pre[i][2] - pre[i][1];
    	a[i].c = pre[i][2] - pre[i][3];
		a[i].idx = i;
	}
	cout<<solve()<<' '; // v = 2
	for(int i=0;i<=n;i++)
    {
    	a[i].a = pre[i][3] - pre[i][0];
    	a[i].b = pre[i][3] - pre[i][1];
    	a[i].c = pre[i][3] - pre[i][2];
    	a[i].idx = i;
	}
	cout<<solve()<<'\n'; // v = 3
}
```
