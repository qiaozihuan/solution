树形 DP 好题，虽然有些卡常。

一个非常暴力的想法，记录 $dp_{i,S}$ 为 $i$ 号节点往上 $5$ 个节点的状态是 $S$，满足要求的方案数。此时，如果 $(i,S)$ 是 $m$ 个限制中的一个，则 $dp_{i,S}=0$，否则 $dp_{i,S}=\displaystyle\prod_{j为i的子节点}\displaystyle\sum_{k=0}^9dp_{j,10000k+\lfloor\frac{S}{10}\rfloor}$。

时间复杂度为 $O(10^{s+1} n)$，$s$ 表示位数，预处理优化一下也是 $O(10^s n)$，显然过不了，而且空间也会炸。

但是显然第 $5$ 个祖先是没有必要枚举的，因为枚举子节点就已经能排除所有不可行的方案。时间复杂度仍然是 $O(10^s n)$，空间复杂度来到了 $O(10^{s-1} n)$，使用空间回收法就能把空间变成 $O(10^{s-1})$，就可以开得下数组了！

继续考虑优化，先转化一下式子，可行的方案可以看作所有的方案减去不可行的方案，而不可行的情况总共就 $m$ 种。所以我们设 $tmp_{i,j}$ 表示第 $i$ 个节点前 $3$ 个数是 $j$ 的可行方案数，可以得到 $tmp_{i,j}=\displaystyle\sum_{k=0}^9dp_{i,j+1000k}$。不可行的方案也就是上面状态为 $S$ 时所有后四位为 $S$ 的前一位的 $dp$ 之和，可以提前预处理一下。这时，时间复杂度来到了 $O(10^{s-1} n)$，卡卡就过了。注意要用循环展开和空间回收，不然会炸。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, tot, id[20005], p[20005], v[20005], s[20005], dp[10005], f[20005][1020], pos[20005];
vector<int> g[20005];
vector<int> recyclebin;
vector<pair<int, int> > mask[20005];
vector<pair<int, int> > sum[20005];
void dfs(int x){
	for(int _ = 0; _ < g[x].size(); _++){
		int i = g[x][_];
		dfs(i);
		for(int j = 0; j < 1000; j += 8){
			f[i][j] = (dp[j] + dp[j + 1000] + dp[j + 2000] + dp[j + 3000] + dp[j + 4000] + dp[j + 5000] + dp[j + 6000] + dp[j + 7000] + dp[j + 8000] + dp[j + 9000]) % 1234567;
			f[i][j + 1] = (dp[j + 1] + dp[j + 1001] + dp[j + 2001] + dp[j + 3001] + dp[j + 4001] + dp[j + 5001] + dp[j + 6001] + dp[j + 7001] + dp[j + 8001] + dp[j + 9001]) % 1234567;
			f[i][j + 2] = (dp[j + 2] + dp[j + 1002] + dp[j + 2002] + dp[j + 3002] + dp[j + 4002] + dp[j + 5002] + dp[j + 6002] + dp[j + 7002] + dp[j + 8002] + dp[j + 9002]) % 1234567;
			f[i][j + 3] = (dp[j + 3] + dp[j + 1003] + dp[j + 2003] + dp[j + 3003] + dp[j + 4003] + dp[j + 5003] + dp[j + 6003] + dp[j + 7003] + dp[j + 8003] + dp[j + 9003]) % 1234567;
			f[i][j + 4] = (dp[j + 4] + dp[j + 1004] + dp[j + 2004] + dp[j + 3004] + dp[j + 4004] + dp[j + 5004] + dp[j + 6004] + dp[j + 7004] + dp[j + 8004] + dp[j + 9004]) % 1234567;
			f[i][j + 5] = (dp[j + 5] + dp[j + 1005] + dp[j + 2005] + dp[j + 3005] + dp[j + 4005] + dp[j + 5005] + dp[j + 6005] + dp[j + 7005] + dp[j + 8005] + dp[j + 9005]) % 1234567;
			f[i][j + 6] = (dp[j + 6] + dp[j + 1006] + dp[j + 2006] + dp[j + 3006] + dp[j + 4006] + dp[j + 5006] + dp[j + 6006] + dp[j + 7006] + dp[j + 8006] + dp[j + 9006]) % 1234567;
			f[i][j + 7] = (dp[j + 7] + dp[j + 1007] + dp[j + 2007] + dp[j + 3007] + dp[j + 4007] + dp[j + 5007] + dp[j + 6007] + dp[j + 7007] + dp[j + 8007] + dp[j + 9007]) % 1234567;
		}
		for(vector<pair<int, int> >::iterator it = mask[i].begin(); it != mask[i].end(); it++){
			vector<pair<int, int> >::iterator it2 = it;
			pair<int, int> j = *it;
			int val = dp[j.first / 10 + j.second * 1000];
			if(it2 == mask[i].begin()){
				sum[i].push_back({j.first, val});
				continue;
			}
			it2--;
			if(it2->first == j.first) sum[i].back().second += val;
			else sum[i].push_back({j.first, val});
			if(sum[i].back().second >= 1234567) sum[i].back().second -= 1234567;
		}
		recyclebin.push_back(id[i]);
	}
	if(recyclebin.empty()) id[x] = ++tot;
	else{
		id[x] = recyclebin.back();
		recyclebin.pop_back();
	}
	int gs = g[x].size();
	for(int i = 0; i < 10000; i += 4){
		long long mul0 = 1, mul1 = 1, mul2 = 1, mul3 = 1;
		for(int _ = 0; _ < gs; _++){
			int j = g[x][_];
			int sz = sum[j].size();
			int s, tmp;
			s = 0;
			while(pos[j] < sz && sum[j][pos[j]].first <= i){ s += sum[j][pos[j]].second; if(s >= 1234567) s -= 1234567; pos[j]++; }
			tmp = f[j][i / 10] - s; if(tmp < 0) tmp += 1234567;
			mul0 = mul0 * tmp % 1234567;
			s = 0;
			while(pos[j] < sz && sum[j][pos[j]].first <= i + 1){ s += sum[j][pos[j]].second; if(s >= 1234567) s -= 1234567; pos[j]++; }
			tmp = f[j][(i + 1) / 10] - s; if(tmp < 0) tmp += 1234567;
			mul1 = mul1 * tmp % 1234567;
			s = 0;
			while(pos[j] < sz && sum[j][pos[j]].first <= i + 2){ s += sum[j][pos[j]].second; if(s >= 1234567) s -= 1234567; pos[j]++; }
			tmp = f[j][(i + 2) / 10] - s; if(tmp < 0) tmp += 1234567;
			mul2 = mul2 * tmp % 1234567;
			s = 0;
			while(pos[j] < sz && sum[j][pos[j]].first <= i + 3){ s += sum[j][pos[j]].second; if(s >= 1234567) s -= 1234567; pos[j]++; }
			tmp = f[j][(i + 3) / 10] - s; if(tmp < 0) tmp += 1234567;
			mul3 = mul3 * tmp % 1234567;
			s = 0;
		}
		dp[i] = mul0;
		dp[i + 1] = mul1;
		dp[i + 2] = mul2;
		dp[i + 3] = mul3;
	}
}
inline int qpow(long long a, int b){
    long long mul = 1LL;
    while(b){
        if(b & 1) mul = mul * a % 1234567;
        a = a * a % 1234567;
        b >>= 1;
    }
    return mul;
}
signed main(){
    cin.tie(0)->sync_with_stdio(0);
	cin >> n >> m;
	for(int i = 1; i < n; i++){
		cin >> p[i];
		g[p[i]].push_back(i);
	}
	for(int i = 1; i <= m; i++){
		cin >> v[i] >> s[i];
		mask[v[i]].push_back({s[i] % 10000, s[i] / 10000});
	}
	for(int i = 0; i < n; i++){
		sort(mask[i].begin(), mask[i].end());
		mask[i].erase(unique(mask[i].begin(), mask[i].end()), mask[i].end());
	}
	dfs(0);
	int sum = 0;
	for(int i = 0; i <= 9000; i += 1000) sum = (sum + dp[i]) % 1234567;
	cout << ((qpow(10, n) - sum) % 1234567 + 1234567) % 1234567;
	return 0;
}
```
