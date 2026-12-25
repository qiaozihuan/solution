我们把每一组的向量都看做点，求一遍凸包。不难由反证法证明，答案一定是从这些凸包上的向量选。所以将问题转化为，从所有凸包上各选一个向量，使总和的模长最大。

我们知道闵可夫斯基和的定义是 $P + Q = \{a + b | a \in P,b \in Q\}$，其中 $P$ 和 $Q$ 是点集。发现，从所有凸包中选一个向量求和后的所有可能情况都在这些凸包的闵可夫斯基和上。我们只需要求出闵可夫斯基和并枚举顶点即可。

求所有凸包的闵可夫斯基和采用分治法。时间复杂度为 $O(N \log N)$，其中点的个数和 $N$ 同级。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 7;
typedef long long LL;
int n, m, stk[N];
bool used[N];
vector<pair<LL, LL> > vn[N];

pair<LL, LL> operator +(const pair<LL, LL> &a, const pair<LL, LL> &b) {
	return {a.first + b.first, a.second + b.second};
}
pair<LL, LL> operator -(const pair<LL, LL> &a, const pair<LL, LL> &b) {
	return {a.first - b.first, a.second - b.second};
}
LL operator *(const pair<LL, LL> &a, const pair<LL, LL> &b) {
	return a.first * b.second - a.second * b.first;
}

vector<pair<LL, LL> > andrew(vector<pair<LL, LL> > node) {
	for(int i = 0; i < node.size(); i ++) used[i] = 0;
	sort(node.begin(), node.end());
	int tp = 1;
	for(int i = 1; i < node.size(); i ++) {
		while(tp > 1 && (node[stk[tp]] - node[stk[tp - 1]]) * 
			(node[i] - node[stk[tp]]) <= 0) used[stk[tp --]] = 0;
		stk[++ tp] = i;
		used[i] = 1;
	}
	int tp1 = tp;
	for(int i = node.size() - 2; i >= 0; i --) {
		if(!used[i]) {
			while(tp > tp1 && (node[stk[tp]] - node[stk[tp - 1]]) * 
				(node[i] - node[stk[tp]]) <= 0) used[stk[tp --]] = 0;
			stk[++ tp] = i;
			used[i] = 1;
		}
	}
	vector<pair<LL, LL> > v;
	for(int i = tp; i >= 1; i --) v.push_back(node[stk[i]]);
	return v;
}

vector<pair<LL, LL> > getsum(vector<pair<LL, LL> > a, vector<pair<LL, LL> > b) {
	vector<pair<LL, LL> > c;
	c.push_back(a[0] + b[0]);
	for(int i = 0; i + 1 < a.size(); i ++) a[i] = a[i + 1] - a[i];
	for(int i = 0; i + 1 < b.size(); i ++) b[i] = b[i + 1] - b[i];
	a.pop_back(), b.pop_back();
	c.resize(a.size() + b.size() + 1);
	merge(a.begin(), a.end(), b.begin(), b.end(), c.begin() + 1,
		[](const pair<LL, LL> &pa, const pair<LL, LL> &pb) {
			return pa * pb < 0;
		});
	for(int i = 1; i < c.size(); i ++) c[i] = c[i] + c[i - 1];
	c.pop_back();
	c.push_back(c[0]);
	return c;
}

vector<pair<LL, LL> > solve(int l, int r) {
	if(l == r) return vn[l];
	int mid = l + r >> 1;
	return getsum(solve(l, mid), solve(mid + 1, r));
}

int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	
	for(int i = 1; i <= n; i ++) {
		cin >> m;
		for(int j = 1; j <= m; j ++) {
			LL x, y; cin >> x >> y;
			vn[i].push_back({x, y});
		}
		vn[i] = andrew(vn[i]);
	}
	
	LL ans = 0;
	vector<pair<LL, LL> > va = solve(1, n);
	for(auto tmp : va) 
		ans = max(ans, tmp.first * tmp.first + tmp.second * tmp.second);
	
	cout << ans;
	
	return 0;
}
```
