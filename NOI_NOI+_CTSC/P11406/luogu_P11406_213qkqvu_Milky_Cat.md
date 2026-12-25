区间的要求就是端点前缀和相同。所以维护下一个前缀和相同的数，注意值域很大，要先把前缀和离散化了。

然后有些数可能不在区间内，或者是包含了小区间，后缀 $\min$ 即可。然后就可以倍增。

然后这个题卡空间好像有点难。我喜欢用 `vector`，卡不过去怎么办？直接把倍增换成八进制，然后空间就小了，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, q, a[400005], nxt[400005], f[400005][7];
vector<int> vec;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
		a[i] += a[i - 1];
		vec.emplace_back(a[i]);
	}
	vec.emplace_back(0);
	sort(vec.begin(), vec.end());
	vec.resize(unique(vec.begin(), vec.end()) - vec.begin());
	for (int i = 0; i <= n; i++)
		a[i] = lower_bound(vec.begin(), vec.end(), a[i]) - vec.begin() + 1;
	for (int i = 0; i <= n; i++)
		nxt[i] = n + 1;
	for (int i = 0; i <= 6; i++)
		f[n + 1][i] = n + 1;
	for (int i = n; ~i; i--){
		f[i][0] = min(nxt[a[i]], f[i + 1][0]);
		nxt[a[i]] = i;
	}
	for (int j = 1; j <= 6; j++)
		for (int i = 0; i <= n; i++)
			f[i][j] = f[f[f[f[f[f[f[f[i][j - 1]][j - 1]][j - 1]][j - 1]][j - 1]][j - 1]][j - 1]][j - 1];
	cin >> q;
	while (q--){
		int l, r;
		cin >> l >> r;
		int u = l - 1, res = 0;
		for (int i = 6; ~i; i--){
			while (f[u][i] <= r){
				u = f[u][i];
				res += (1 << (i * 3));
			}
		}
		cout << res << "\n";
	}
	return 0;
}
```
