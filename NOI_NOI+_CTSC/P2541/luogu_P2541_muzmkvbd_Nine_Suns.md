一个 $\mathcal O((\sum M)\log M+(k\log k+\sum M)\log V)$ 的做法，虽然复杂度有点劣但更容易想到。

显然的，答案是关于 $k$ 的下凸函数，于是我们考虑二分它在 $k$ 处的斜率，也就是所选的所有机械牛型号造价的 $\max$，考虑如何 check 一个斜率是否合法。

假设此时我们要 check 的斜率为 $x$，首先我们对 $p_i$ 进行排序，并令 $p_{i,j}\gets p_{i,j}-p_{i,0}$，接着实时维护一个小根堆表示当前机械牛造价小于等于 $x$ 的所有方案的造价。因为我们对 $p$ 进行了类似差分的操作，于是有 $c_{i,0}=0$，也就是说，一旦当前小根堆的大小大于等于 $k$，就可以让后面的 $c$ 全取到 $0$ 制造出 $k$ 种合法的方案。否则，对于一个 $c_{i,j}(j>0)$，我们从小根堆从小到大枚举元素，若当前值 $v+c_{i,j}\le x$ 则在枚举结束后将其加入小根堆，否则停止。在过程中，若小根堆元素 $\ge k$，则可以直接返回合法。由这一判断可以保证单次 check 的复杂度为 $\mathcal O(k\log k+\sum M)$。

  于是我们可以得到答案函数在 $k$ 处的斜率 $l$，接着我们令 $x=l-1$ 再进行一次 check，显然 check 时小根堆的元素数量小于 $k$，而此时堆里所有元素都是必选的。我们记此时所有堆中元素的和为 $S$，数量为 $c$，答案即为 $S+(k-c)l+k(\sum c_{i,0})$。最后的 $k(\sum c_{i,0})$ 是补回我们 check 时差分减掉的代价。

  
```cpp
#include <bits/stdc++.h>
#define pb push_back

using namespace std;
typedef long long ll; 
const int N = 1e5+5; 
int n, k, kl; 
vector <ll> c[N]; 
ll s; 
priority_queue <ll, vector <ll>, greater <ll> > pq; 
vector <ll> tp, tq;  

bool chk (ll v, int k) {
	while (pq.size()) pq.pop(); 
	pq.push(0); s = 0; 
	for (int i = 1;i <= n;i++) { 
		tp.clear(); 
		for (int j = 1;j < c[i].size();j++) {
			tq.clear(); 
			while (pq.size() && pq.top()+c[i][j] <= v) {
				tp.pb(pq.top()+c[i][j]); s += pq.top()+c[i][j]; tq.pb(pq.top()); pq.pop(); 
				if (tp.size()+tq.size()+pq.size() >= k) return 1; 
			}
			while (tq.size()) pq.push(tq.back()), tq.pop_back(); 
		}
		while (tp.size()) pq.push(tp.back()), tp.pop_back(); 
	}
	return 0; 
}

void solve (ll v) {
	while (pq.size()) pq.pop(); 
	pq.push(0); s = 0; kl = 1;  
	for (int i = 1;i <= n;i++) { 
		tp.clear(); 
		for (int j = 1;j < c[i].size();j++) {
			tq.clear(); 
			while (pq.size() && pq.top()+c[i][j] <= v) {
				tp.pb(pq.top()+c[i][j]); s += pq.top()+c[i][j]; tq.pb(pq.top()); pq.pop(); 
				++kl; 
			}
			while (tq.size()) pq.push(tq.back()), tq.pop_back(); 
		}
		while (tp.size()) pq.push(tp.back()), tp.pop_back(); 
	}
}

int main () {
	ios::sync_with_stdio(false); 
	cin.tie(0); cout.tie(0); 
	cin >> n >> k; ll D = 0; 
	for (int i = 1;i <= n;i++) {
		int L; cin >> L; 
		while (L--) {
			int x; cin >> x; 
			c[i].pb(x); 
		}
		sort(c[i].begin(), c[i].end()); 
		D += c[i][0];
		for (int j = 1;j < c[i].size();j++) c[i][j] -= c[i][0]; c[i][0] = 0; 
	}
	ll l = 0, r = 1e13; 
	while (l < r) {
		ll mid = l+r>>1; 
		if (chk(mid, k)) r = mid;
		else l = mid+1; 
	}
	solve(l-1); 
	cout << s+(k-kl)*l+D*k; 
	return 0; 
}
```
