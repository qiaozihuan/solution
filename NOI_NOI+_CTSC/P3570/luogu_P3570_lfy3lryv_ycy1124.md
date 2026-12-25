难评，场上看错题调试 3h，然后开 vector 被卡空间了。
## 思路
讲个笑话，把题目看成中途抢过同一个房子的数量。这个东西其实也很可做。下面先只考虑 1 号贼。我们显然只需要考虑两人能否分别经过某个房子即可，考虑贪心，由于每个人抢的房子不存在同色，因此你可以将路径分为到达 $i$ 房子之前和之后。此时我们只需要分别满足前后存在合法路径即可。考虑我们可以将到达 $i$ 之后的路径反着做，直接考虑从 $n$ 开始按抢劫顺序走到颜色为 $j$ 的房间时最少要经过多少。这个直接扫一遍维护即可。同时为了使得我们的起点房间颜色相同，直接在维护一个按顺序抢劫到 $i$ 房间的起点离 $1$ 最远在哪里。这样子可以使得我们能取到的颜色数量最多。最后只需要判断两个人能取到的合法起点区间内是否有颜色相同的房子。注意到每种颜色一定取最靠左右的做起点最优，因此直接维护出这些点对即可。复杂度 $O(n)$。

但是我们不需要维护中途的节点，因此直接判断这个节点的颜色是否等于终点再 check 即可。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int n, k, c[N], m, l, cl[N], cr[N], posl[N], posr[N], yul[N], yur[N], leil[N], leir[N], lst[N], mx[N], mn[N], sbT2[N], cnt;
vector <int> ans;
bool check(int x, int y) {
	// if(x > n) {
		// return 0;
	// }
	return (sbT2[x] >= y ? 1 : 0);
}
int main() {
	// freopen("meet.in", "r", stdin);
	// freopen("meet.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> k;
	for(int i = 1; i <= n; i ++) {
		cin >> c[i];
		mx[c[i]] = max(mx[c[i]], i);
		if(mn[c[i]] == 0) {
			mn[c[i]] = i;
		}
	}
	for(int i = 1; i <= k; i ++) {
		if(mx[i]) {
			sbT2[mn[i]] = max(sbT2[mn[i]], mx[i]);
		}
	}
	for(int i = 2; i <= n; i ++) {
		sbT2[i] = max(sbT2[i], sbT2[i - 1]);
	}
	cin >> m >> l;
	for(int i = 1; i <= m; i ++) {
		cin >> cl[i];
		if(posl[cl[i]]) {
			while(1);
		}
		posl[cl[i]] = i;
	}
	for(int i = 1; i <= l; i ++) {
		cin >> cr[i];
		if(posr[cr[i]]) {
			while(1);
		}
		posr[cr[i]] = i;
	}
	int tmp = m;
	for(int i = n; i > 1; i --) {
		if(c[i] == cl[tmp]) {
			yul[tmp] = i;
			tmp --;
		}
	}
	tmp = l;
	for(int i = 1; i < n; i ++) {
		if(c[i] == cr[tmp]) {
			yur[tmp] = i;
			tmp --;
		}
	}
	for(int i = 2; i <= n; i ++) {
		if(!posl[c[i]]) {
			continue;
		}
		if(posl[c[i]] == 1) {
			leil[i] = i - 1;
			lst[posl[c[i]]] = leil[i];
		}
		else {
			leil[i] = lst[posl[c[i]] - 1];
			lst[posl[c[i]]] = leil[i];
		}
	}
	for(int i = 1; i <= n; i ++) {
		lst[i] = 0;
	}
	for(int i = n - 1; i >= 1; i --) {
		if(!posr[c[i]]) {
			continue;
		}
		if(posr[c[i]] == 1) {
			leir[i] = i + 1;
			lst[posr[c[i]]] = leir[i];
		}
		else {
			leir[i] = lst[posr[c[i]] - 1];
			lst[posr[c[i]]] = leir[i];
		}
	}
	for(int i = 1; i <= n; i ++) {
		// cout << i << ' ' << posl[c[i]] << ' ' << posr[c[i]] << ' ' << yul[posl[c[i]]] << ' ' << yur[posr[c[i]]] << ' ' << leil[i] << ' ' << leir[i] << '\n';
		if(!posl[c[i]] || !posr[c[i]] || c[i] != cl[m]) {
			continue;
		}
		if(yul[posl[c[i]]] < i || yur[posr[c[i]]] > i || !yul[posl[c[i]]] || !yur[posr[c[i]]]) {
			continue;
		}
		if(leil[i] == 0 || leir[i] == 0) {
			continue;
		}
		if(check(leil[i], leir[i])) {
			ans.push_back(i);
		}
	}
	cout << ans.size() << '\n';
	for(auto it : ans) {
		cout << it << ' ';
	}
	return 0;
}
```
