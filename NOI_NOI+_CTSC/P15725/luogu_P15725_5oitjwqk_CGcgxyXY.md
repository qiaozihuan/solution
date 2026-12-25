# [P15725 [JAG 2023 Summer Camp #3] LCP Queries](https://www.luogu.com.cn/problem/P15725)  
## Description
给出 $n$ 个字符串 $s_1,s_2,\dots,s_n$ 和 $m$ 个字符串 $t_1,t_2,\dots,t_m$。  

有 $q$ 次询问，每次将 $k$ 个 $t$ 串 $t_{a_1},t_{a_2},\dots,t_{a_k}$ 拼接到一起得到字符串 $x=t_{a_1}+t_{a+2}+\dots+t_{a_k}$（其中 $+$ 表示字符串拼接）。  
求出 $\sum_{i=1}^n \operatorname{LCP}(u,s_i)$。  
其中 $\operatorname{LCP}(x,y)$ 表示 $x$ 和 $y$ 最长公共前缀的长度。

## Solution
直接暴力显然行不通。  

由于要求最长公共前缀，可以想到使用 Trie。

将每一个 $s_i$ 插入 Trie，并将每一个非空前缀对应的节点点权加一。  
那么查询就是询问 $u$ 对应节点到根的点权和。  

由于是到根路径和，可以先做一遍树上前缀和，这样只要找到 $u$ 对应节点即可。

求最长公共前缀有经典算法：哈希 + 二分，现在考虑放到树上。  

因为访问不存在的节点没有意义，只需要求出使得 $u$ 的前缀在 Trie 上存在的最长前缀即可。  

显然合法的前缀具有单调性，符合二分的逻辑。

那么只需要把每一个 Trie 里面的前缀的哈希值存下来，每次二分一个前缀求出哈希值并判断这个哈希值是否存在即可。  
可以使用 `unordered_map` 存储 Trie 上前缀的哈希值对应的节点编号，使用 `.find()` 判断是否存在即可。  

然后是求出 $u$ 前缀的哈希值。

直接求显然是不行的，但是由于 $u$ 是由 $t$ 拼接成的，可以考虑记录每一个拼接前缀段的哈希值，查询时二分找到最后一个完整段，然后再计算不完整段的影响即可。  

外面的二分次数为 $O(\log \min(|u|,\max_{i=1}^n |s_i|))$，一次 `check()` 复杂度 $O(\log k)$。

总复杂度 $O(\sum |s_i|+\sum |t_i|+\sum k+\sum \log \min(|u|,\max_{i=1}^n |s_i|)\log k)$。  

空间线性。

## Code
注意哈希值很多，单哈希会被卡。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N = 2e5 + 5, P = 1e9 + 7, Q = 1e9 + 9;
int n, m, q;
string s, t[N];
vector<int> ht[N][2];
struct node {
	int son[26];
	ll sum;
	int ha[2];
} tr[N];
int cnt = 1, maxd;
struct HASH {
	size_t operator()(const pair<int, int>&x)const{return(size_t)x.first << 32 | x.second;}
};
unordered_map<pair<int, int>, int, HASH> nod;
int k, a[N];
ll sum[N];
int pw[N][2];
int ha[N][2];
pair<int, int> get(ll mid){
	if (!mid) return {tr[1].ha[0], tr[1].ha[1]};
	int p = lower_bound(sum + 1, sum + k + 1, mid) - sum;
	int len = mid - sum[p - 1];
	int h1 = 1LL * ha[p - 1][0] * pw[len][0] % P + ht[a[p]][0][len - 1];
	int h2 = 1LL * ha[p - 1][1] * pw[len][1] % Q + ht[a[p]][1][len - 1];
	return {h1 % P, h2 % Q};
}
void dfs(int u){
	rep(i, 0, 25) if (tr[u].son[i]){
		int v = tr[u].son[i];
		tr[v].sum += tr[u].sum;
		dfs(v);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	rep(i, 1, n){
		cin >> s;
		maxd = max(maxd, (int)s.size());
		int u = 1;
		for (char c : s){
			int & v = tr[u].son[c - 'a'];
			if (!v){
				v = ++cnt;
				tr[v].ha[0] = (tr[u].ha[0] * 131LL + c) % P;
				tr[v].ha[1] = (tr[u].ha[1] * 13331LL + c) % Q;
				nod[{tr[v].ha[0], tr[v].ha[1]}] = v;
			}
			++tr[v].sum;
			u = v;
		}
	}
	pw[0][0] = pw[0][1] = 1;
	rep(i, 1, maxd) pw[i][0] = pw[i - 1][0] * 131LL % P;
	rep(i, 1, maxd) pw[i][1] = pw[i - 1][1] * 13331LL % Q;
	dfs(1);
	cin >> m;
	rep(i, 1, m){
		cin >> t[i];
		ht[i][0].resize(t[i].size());
		ht[i][0][0] = t[i][0];
		rep(j, 1, t[i].size() - 1) ht[i][0][j] = (ht[i][0][j - 1] * 131LL + t[i][j]) % P;
		ht[i][1].resize(t[i].size());
		ht[i][1][0] = t[i][0];
		rep(j, 1, t[i].size() - 1) ht[i][1][j] = (ht[i][1][j - 1] * 13331LL + t[i][j]) % Q;
	} cin>>q;
	while (q--){
		cin >> k;
		rep(i, 1, k){
			cin >> a[i];
			sum[i] = sum[i - 1] + t[a[i]].size();
			ha[i][0] = (1LL * ha[i - 1][0] * pw[t[a[i]].size()][0] % P + ht[a[i]][0][t[a[i]].size() - 1]) % P;
			ha[i][1] = (1LL * ha[i - 1][1] * pw[t[a[i]].size()][1] % Q + ht[a[i]][1][t[a[i]].size() - 1]) % Q;
		}
		int l = 0, r = min(1LL * maxd, sum[k]);
		while (l < r){
			int mid = (l + r + 1) >> 1;
			if (nod.find(get(mid)) != nod.end()) l = mid;
			else r = mid - 1;
		}
		int u = nod[get(l)];
		cout << tr[u].sum << '\n';
	}
	return 0;
}
```
