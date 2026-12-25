可以考虑半平面交的思想，在看这个题前先可以看看 [P3194](https://www.luogu.com.cn/problem/P3194)。

考虑画出所有赛车的 $x-t$ 曲线图，可以看出此题就是在 P3194 的基础上，限制了 $x\ge 0$ 的范围。

不过还有个细节上的差异就是如果有多条直线交于同一点那么这几条直线都要算进去。

其实可以不用半平面交这么复杂，记 $t=0$ 时刻具有最大截距的直线的集合为 $S$，注意到 $S$ 中的直线总能算进答案中，并且其它直线要算进答案的必要条件是斜率比 $S$ 中所有直线的斜率都大。

于是可以只考虑斜率大于 $S$ 中斜率的最大值的直线，用维护凸包的思想维护一个单调栈就做完了。

记得特判多条直线交于一点。

::::success[code]
```cpp
# include <bits/stdc++.h>  
# define max(a,b) ((a)>(b) ? (a) : (b))  
# define min(a,b) ((a)<(b) ? (a) : (b))  
# define abs(a) ((a)> 0  ? (a) : -(a))  
# define space ' '  
# define endl '\n'  
# define int long long  
using namespace std;  
const int maxn = 1e4 + 5;
const double eps = 1e-9;
struct line {
	int k, b, id;
};

bool check(line a, line b, line l) {
	double x = (a.b - b.b) * 1.0 / (b.k - a.k), y = a.k * x + a.b;
	if (y < l.k * x + l.b - eps) {
		return true;
	} else {
		return false;
	}
}

bool operator < (const line &a, const line &b) {
	return (a.k == b.k ? a.b < b.b : a.k < b.k);
}

int qwq, n, maxb = -1, maxk = -1, tp;
line l0[maxn], l[maxn], stk[maxn];
vector<int> ans;
signed main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cin >> qwq;
    for (int i = 1; i <= qwq; i ++) {
    	cin >> l0[i].b;
    	l0[i].id = i;
    	maxb = max(maxb, l0[i].b);
	}
    for (int i = 1; i <= qwq; i ++) {
    	cin >> l0[i].k;
    	if (l0[i].b == maxb) {
    		maxk = max(maxk, l0[i].k);
		}
	}
	
	
	for (int i = 1; i <= qwq; i ++) {
		if (maxb == l0[i].b && l0[i].k != maxk) {
			ans.push_back(l0[i].id);
		}
	}
	
	for (int i = 1; i <= qwq; i ++) {
		if (l0[i].k > maxk || (l0[i].b == maxb && l0[i].k == maxk)) {
			l[++n] = l0[i];
		}
	}
		
	sort(l + 1, l + 1 + n);
	stk[++tp] = l[1];
	for (int i = 2; i <= n; i ++) {
		while (tp >= 2 && check(stk[tp], stk[tp-1], l[i])) tp --;
		stk[++tp] = l[i];
	}
	for (int i = 1; i <= tp; i ++) {
		ans.push_back(stk[i].id);
	}
	sort(ans.begin(), ans.end());
	cout << ans.size() << endl;
	for (int v : ans) {
		cout << v << ' ';
	}
	return 0;  
}
```
::::
