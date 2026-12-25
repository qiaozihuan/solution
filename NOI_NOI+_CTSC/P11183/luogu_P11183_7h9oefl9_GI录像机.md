## 思路

对原序列建立线段树，发现所有合法的区间都是线段树上的结点。考虑在线段树上进行计算。

显然染色先染大段再染小段，所以顺序是确定的。

设 $dp_{pos,c}$ 表示在线段树结点 $pos$ 进行一次给对应区间全部染成 $c$ 操作使对应区间合法的最少操作数。

在建线段树时，如果已经访问到了只含一种颜色的区间，直接返回，此时显然 $dp_{pos,c} = 1$。这样访问到的结点只有 $nk$ 级别，使用动态开点线段树。

发现尽可能对大区间染色一定不劣，因为给 $lson$ 和 $rson$ 分别染色就等于对 $pos$ 染色再对其中一个儿子染色。

所以得到 dp 方程 $dp_{pos,c1}=\min dp_{lson,c1}+dp_{rson,c1}-1,dp_{lson,c1}+minn_{rson},dp_{rson,c1}+minn_{lson}$。

其中 $minn_{pos}=\min dp_{pos,c}$。

这样我们就有了一个 $O(n^2k)$ 的做法。

因为每次染大区间一定是染区间内目标序列包含的颜色，而每种颜色（假设所有 $v$ 互不相同）最多会出现在 $k$ 级别个区间内，所以对于每个 $pos$，只需要计算其包含颜色的 $dp$ 值即可。

实现优秀的话可以 $O(nk)$。

## 代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
int read() {
    int x = 0, f = 1;
    char c = getchar();
    while(c > '9' || c < '0') {
        if(c == '-')f = -f;
        c = getchar();
    }
    while(c <= '9' && c >= '0') {
        x = x * 10 + c - '0';
        c = getchar();
    }
    return x * f;
}
void write(int x) {
    if(x < 0) {
        putchar('-');
        x = -x;
    }
    if(x > 9)write(x / 10);
    putchar(x % 10 + '0');
}
const int N = 1e5 + 10, INF = 0x3f3f3f3f, MOD = 1e9 + 7;
int tot, k, n, m, c[N], v[N], minn[N], rt, rem[N], cnt;
vector<int>dp[N];
vector<int>col[N];
map<int, int>mp;
struct Node {
	int lson, rson, c;
}a[(int)3e6 + 10];
void modify(int &pos, int l, int r, int L, int R, int co) {
	if(!pos)pos = ++tot;
	if(L <= l && r <= R) {
		a[pos].c = co;
		return;
	}
	int mid = (l + r) >> 1;
	if(L <= mid)modify(a[pos].lson, l, mid, L, R, co);
	if(mid + 1 <= R)modify(a[pos].rson, mid + 1, r, L, R, co);
}
void calc(int pos) {
	int now = ++tot, l, r;
	dp[now].clear(), col[now].clear();
	if(a[pos].c) {
		dp[tot].push_back(1);
		col[tot].push_back(a[pos].c);
		minn[tot] = 1;
		return;
	}
	minn[now] = INF;
	calc(a[pos].lson);
	l = tot;
	calc(a[pos].rson);
	r = tot;
	for(int i = 0; i < dp[l].size(); i++) {
		dp[now].push_back(dp[l][i] + minn[r]);
		col[now].push_back(col[l][i]);
		rem[col[l][i]] = i + 1;
		minn[now] = min(minn[now], dp[l][i] + minn[r]);
	}
	for(int i = 0; i < dp[r].size(); i++) {
		int id = rem[col[r][i]] - 1;
		if(id != -1) {
			dp[now][id] = min(dp[now][id], dp[r][i] + min(dp[l][id] - 1, minn[l]));
			minn[now] = min(minn[now], dp[now][id]);
		}
		else {
			dp[now].push_back(dp[r][i] + minn[l]);
			col[now].push_back(col[r][i]);
			minn[now] = min(minn[now], dp[r][i] + minn[l]);
		}
	}
	for(int i = 0; i < dp[l].size(); i++)rem[col[l][i]] = 0;
	tot = now;
}
signed main() {
	freopen("data.in", "r", stdin);
    freopen("data.out", "w", stdout);
    k = read(), n = read(), m = read();
    int l = 0, r = -1;
    for(int i = 1; i <= n; i++) {
    	c[i] = read(), v[i] = read();
    	r = l + c[i] - 1;
    	if(!mp[v[i]])mp[v[i]] = ++cnt;
    	modify(rt, 0, (1 << k) - 1, l, r, mp[v[i]]);
    	l = r + 1;
	}
	tot = 0;
	calc(rt);
	write(minn[1]);
    return 0;
}
```
