[传送门](https://www.luogu.com.cn/problem/P12761)
### 前言
首先我们先把区间化到点上，即令 $i$ 这个点，表示 $i\sim i + 1$ 这一段区间，并将读入的 $r - 1$。

当然，对所有区间的去重也是要的，因为对于一个区间 $(l,r)$ 来说，现在有一个又比你年轻又比你强的区间 $(ll,rr)$，有 $ll \ge l \text{ 且 } rr \le r$。

当你考虑完区间 $(ll,rr)$ 后，区间 $(l,r)$ 一定能被覆盖到，所以 $(l,r)$ 就可以退役了。
### 暴力
我们定义两个 dp 数组，分别为：
1. $f_i$：表示在第 $i$ 个点查票，且覆盖了 $1 \sim i$ 中的所有区间所用的最小查票次数；
2. $g_i$：表示在第 $i$ 个点查票，用最小查票次数查完 $1 \sim i$ 中所有区间的方案数。

自然的，我们得出了如下的暴力转移式：
$$f_i = \min_{j = k}^{i - 1} f_j + 1$$
其中 $k$ 为 $1 \sim i - 1$ 中最小的 $k$，使得没有任何一个完整的区间被包含在 $k \sim i - 1$ 之间，则方案数如下：
$$g_i = \sum_{l = k}^{i - 1} g_l \operatorname{and} f_l + 1 = f_i$$
我们如何求出 $k$？

可以先给所有区间按左端点排一遍序，因为我们给所有区间去过重了，所以现在一定有 $l_i > l_{i - 1} \text{ 且 } r_i > r_{i - 1}$，因此拿一个指针 $st$ 来记录就可以了。

那如何求答案呢？我们可以新建一个区间在 $m + 1$ 的位置。
$$ans_f = f_{m + 1} - 1$$
$$ans_g = g_{m + 1}$$
### 优化
注意到其实 $f$ 数组是单调不减的，所以：
$$f_i = \min_{j = k}^{i - 1} f_j + 1$$
其实 $f_i = f_k + 1$，只需 $O(1)$ 就可以转移，那如何处理 $g$ 数组呢？

我们只要搞一个前缀和维护 $g_i$ 的值，在每次二分一下我们需要加的区间是多少就可以了。
### 正解
其实上文的思路以经大差不差，但 $m \le {10}^9$，所以要想通过此题，我们必须带上离散化，但这样我们的前缀和数组就要改改了：
$$sum_i = sum_{i - 1} + g_i \times (c_i - c_{i - 1})$$
这样就做完了。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1000010;
const int inf = 1e9 + 7;
const int hs = 131;// 或 1331
//unsigned long long 
//cout << fixed << setprecision(3)
//cout << setw(5) << 
//continue
struct S{
	int l, r;
}a[maxn], b[maxn];
bool vis[maxn];
bool cmp(S a, S b){
	if(a.l == b.l) return a.r > b.r;
	return a.l < b.l;
}
struct S1{
	int id, w;
	bool operator < (const S1 & a) const{
		return w < a.w;
	}
};
priority_queue<S1> q;
int sum[maxn], dp[maxn], dp1[maxn], c[maxn];
signed main(){
    // freopen("detect.in", "r", stdin);
    // freopen("detect.out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin >> t;
    while(t--){
    	int m, n, cnt = 0, cnt1 = 0;
    	cin >> m >> n;
    	for(int i = 1;i <= n;i++){
    		cin >> a[i].l >> a[i].r;
    		a[i].r--;
    		vis[i] = 0;
    	}
    	sort(a + 1, a + 1 + n, cmp);
    	for(int i = 1;i <= n;i++){
    		while(!q.empty() && q.top().w >= a[i].r) vis[q.top().id] = 1, q.pop();
    		q.push({i, a[i].r});
    	}
    	while(!q.empty()) q.pop();
    	for(int i = 1;i <= n;i++){
    		if(vis[i]) continue;
    		b[++cnt] = a[i];
    		c[++cnt1] = a[i].l, c[++cnt1] = a[i].r;
    	}
    	sort(c + 1, c + 1 + cnt1);
    	int len = unique(c + 1, c + 1 + cnt1) - c - 1;
    	for(int i = 1;i <= cnt;i++){
    		b[i].l = lower_bound(c + 1, c + 1 + len, b[i].l) - c;
    		b[i].r = lower_bound(c + 1, c + 1 + len, b[i].r) - c;
    	}
    	int st = 1;
    	sum[0] = 1;
    	dp1[0] = 1;
    	c[len + 1] = m + 1;
    	for(int i = 1;i <= len + 1;i++){
    		while(st <= cnt && b[st].r < i) st++;
    		dp[i] = dp[b[st - 1].l] + 1;
    		int l = b[st - 1].l, r = b[st - 1].r, ans = 0;
    		while(l <= r){
    			int mid = (l + r) / 2;
    			if(dp[mid] == dp[i] - 1) ans = mid, l = mid + 1;
    			else r = mid - 1;
    		}
    		if(st == 1) dp1[i] = sum[ans];
    		else dp1[i] = sum[ans] - sum[b[st - 1].l] + dp1[b[st - 1].l] + inf;
    		dp1[i] %= inf;
    		sum[i] = sum[i - 1] + dp1[i] * (c[i] - c[i - 1]) % inf; 
    		sum[i] %= inf;
    	}
    	cout << dp[len + 1] - 1 << ' ' << dp1[len + 1] << "\n";
    }
    return 0;
}
```
感谢阅读！
