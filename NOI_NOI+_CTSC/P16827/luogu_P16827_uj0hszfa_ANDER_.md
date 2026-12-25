### Hint1
判断 $T_{1\sim i},T_{i \sim |T|}$ 是否是语言集合中，某个字符串的前后缀。

### Hint2
对于中间段，钦定某位置 $i$ 为其左端点且中间段是某个前缀，或为其右端点且中间段是某个后缀，计算方案数。并指出算法是否不重不漏。

### Hint3
指出算重对应的充要条件，单独解决。

### Solution

使用哈希，把所有 $S$ 的前后缀放入 `map` 即可做到 $\Theta(n) - \Theta(1)$ 快速判断。这样就可以检查一个方案的第一段和最后一段是否合法。

考虑预处理 $p_i,f_i$ 分别表示 $T_{1\sim i},T_{i\sim |T|}$ 是否是一个字符串的前后缀。预处理 $pre_i$ 表示使用前缀，最多匹配到 $T_{i \sim pre_i}$，$suf_i$ 表示使用后缀，最多匹配到 $T_{suf_i\sim i}$。定义一组方案 $(i,j)$ 表示把 $T$ 划分为 $[1,i],[i + 1,j - 1],[j,|T|]$ 三段。给出合法条件：

- $j - i \ge 2$。
- $p_i,f_j$ 均成立。
- $pre_{i + 1} \ge j - 1$ 或 $suf_{j - 1} \le i + 1$。

条件三提示容斥。

只考虑 $pre_{i + 1} \ge j - 1$ 时，联立 $j - i \ge 2$ 得 $i + 2 \le j \le pre_{i + 1}+1$。前缀和做到 $\Theta(n)$。

只考虑 $suf_{j - 1} \le i + 1$ 时，联立 $j - i \ge 2$ 得 $suf_{j - 1} - 1 \le i\le j - 2$。同样前缀和做到 $\Theta(n)$。

两条件同时成立时，考虑二维数点。$p_i$ 成立时，在 $(i + 1,pre_{i + 1})$ 上放一个点。同上得到，对于合法的 $j$，对应的 $i$ 相当于查询第一维属于 $[suf_{j - 1},j - 1]$，第二维属于 $[i -1,+\infty]$ 的点数。按照第二维降序扫描线即可树状数组 $\Theta(L_2\log L_2)$ 解决。

### code

``` cpp
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;
using ull = unsigned long long;

const int N = 2e6 + 5;
const ull P = 212370440130137957;

int n, q;
int sm[N], prr[N], sff[N];
bool pr[N], sf[N];
ull pw[N], hsh[N];
vector<int> V[N];
vector<pair<int, int>> Q[N]; 
unordered_map<ull, bool> mpp, mps;
int gtc(char c) {
	return (islower(c) ? c - 'a' + 1 : c - 'A' + 27);
}
ull gth(int l, int r) {
	return hsh[r] - hsh[l - 1] * pw[r - l + 1];
}
struct BIT {
	int k;
	int t[N];
	void init(int k_) {
		k = k_;
		fill(t + 1, t + k + 1, 0);
		return;
	}
	void upd(int p, int d) {
		while(p <= k) t[p] += d, p += -p & p;
		return;
	}
	int qry(int p) {
		int s = 0;
		while(p) s += t[p], p -= -p & p;
		return s;
	}
	int qry(int l, int r) {
		return (l > r ? 0 : qry(r) - qry(l - 1));
	}
} T;
void TEST() {
	cin>>n>>q;
	for(int i = 1 ; i <= n ; i ++) {
		int m;
		string s;
		cin>>s;
		m = s.size();
		s = " " + s;
		for(int i = 1 ; i <= m ; i ++) hsh[i] = hsh[i - 1] * P + gtc(s[i]);
		for(int i = 1 ; i <= m ; i ++) mpp[gth(1, i)] = true, mps[gth(i, m)] = true;
	}
	while(q --) {
		int m;
		ll ans = 0;
		string s;
		cin>>s;
		m = s.size();
		s = " " + s;
		for(int i = 1 ; i <= m ; i ++) hsh[i] = hsh[i - 1] * P + gtc(s[i]), Q[i].clear(), V[i].clear();
		for(int i = 1 ; i <= m ; i ++) pr[i] = mpp.count(gth(1, i)) | mps.count(gth(1, i)), sf[i] = mpp.count(gth(i, m)) | mps.count(gth(i, m));
		for(int i = 1 ; i <= m ; i ++) {
			int L = i, R = m;
			prr[i] = -1;
			while(L <= R) {
				int mid = (L + R) >> 1;
				if(mpp.count(gth(i, mid))) prr[i] = mid, L = mid + 1;
				else R = mid - 1;
			}
			L = 1, R = i;
			sff[i] = -1;
			while(L <= R) {
				int mid = (L + R) >> 1;
				if(mps.count(gth(mid, i))) sff[i] = mid, R = mid - 1;
				else L = mid + 1;
			}
		}
		fill(sm, sm + m + 1, 0);
		for(int i = 1 ; i <= m - 2 ; i ++) if(pr[i] && prr[i + 1] != -1) sm[i + 2] ++, sm[prr[i + 1] + 2] --;
		for(int i = 1 ; i <= m ; i ++) {
			sm[i] += sm[i - 1];
			if(sf[i]) ans += sm[i];
		}
		fill(sm, sm + m + 1, 0);
		for(int i = 3 ; i <= m ; i ++) if(sf[i] && sff[i - 1] != -1) sm[sff[i - 1] - 1] ++, sm[i - 1] --;
		for(int i = 1 ; i <= m ; i ++) {
			sm[i] += sm[i - 1];
			if(pr[i]) ans += sm[i];
		}
		T.init(m);
		for(int i = 1 ; i < m ; i ++) if(pr[i] && prr[i + 1] != -1) V[prr[i + 1]].push_back(i + 1);
		for(int i = 2 ; i <= m ; i ++) if(sf[i] && sff[i - 1] != -1) Q[i - 1].push_back({sff[i - 1], i - 1});
		for(int i = m ; i >= 1 ; i --) {
			for(auto j : V[i]) T.upd(j, 1);
			for(auto j : Q[i]) ans -= T.qry(j.first, j.second);
		}
		cout<<ans<<endl;
	}
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	pw[0] = 1;
	for(int i = 1 ; i < N ; i ++) pw[i] = pw[i - 1] * P;
	while(TC --) TEST();
	return 0;
}
```
