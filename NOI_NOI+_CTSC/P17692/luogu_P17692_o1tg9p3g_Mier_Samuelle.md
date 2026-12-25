考虑依次插入 $n,n-1,\dots,1$。若将某个数插入 $a,b$ 的空隙中，则贡献为 $\min(a,b)$。大根堆维护所有空隙的贡献，每次取出最大的一个（设为 $v$），分类讨论：

- 若 $v>k$，则该空隙不能选，且由于 $k$ 不会变大，后续也不可能再选，弃之；
- 若 $k-v=1$，则由于不可能获得恰为 $1$ 的贡献，该空隙不能选，且由于贡献至少为 $2$，再选一次后将有 $v>k$，不可能再选 $v$，弃之；
- 若 $v \le k$ 且 $k-v \ne 1$，则该空隙可选，直接插入，令 $k \leftarrow k-v$，并将新产生的空隙入堆；
- 若没有找到可以插入的空隙，则插入最左侧。

这个策略一定最优，因为 $[2,n-1]$ 中的每种贡献都会出现，不必担心凑不出 $k$。链表维护 $p$，复杂度 $O(n \log n)$。

所以这也能评紫？？

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 2e6 + 10;
typedef long long ll;
int nxt[MAXN], head;
void solve(){
	int n;
	ll k;
	cin >> n >> k;
	head = n;
	nxt[n] = -1;
	priority_queue <pair<int, int>> q; 
	for (int i = n - 1; i >= 1; i--){
		int v = -1, l = -1;
		while (!q.empty()){
			int nv = q.top().first, nl = q.top().second;
			if (nv > k || k - nv == 1){
				q.pop();
			}
			else{
				v = nv;
				l = nl;
				q.pop();
				break;
			}
		}
		if (v != -1){
			k -= v;
			nxt[i] = nxt[l];
			nxt[l] = i;
			q.push({i, l});
			q.push({i, i});
		}
		else{
			nxt[i] = head;
			head = i;
			q.push({i, i});
		}
	}
	if (k > 0){
		cout << "-1\n";
		return;
	}
	for (int i = 1; i <= n; i++){
		cout << head << " ";
		head = nxt[head];
	}
	cout << "\n";
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t, c;
	cin >> t >> c;
	while (t--){
		solve();
	}
	return 0;
}
```

:::
