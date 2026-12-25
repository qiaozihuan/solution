## 前言

大胆猜，大胆猜，猜出来就赢了。

## 思路

首先我们**大胆猜**：每次操作要经可能的多匹配几个字符。

这个东西，证明起来也比较容易吧。感性理解，就是说如果一个串不取到底，剩下的分给别的串，那么一定可以把别的串的前缀拿过来接到这个后面，使得这个字符串尽可能的长，而总字符串个数单调不增。

那这个问题就是一个较为容易的问题。

考虑到最长匹配是 SAM 板子，于是我们拿出板子，然后遍历答案串如果能跳就跳不能跳就回到起点即可。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define pii pair<int, int>
#define piii pair<pii, int>
#define fi first
#define se second
const int N = 5e4 + 5, M = 1e6 + 5;
const int inf = 1e9, mod = 1e9 + 7;
const ll INF = 1e18;

namespace ARIS0_0{
	int n, m;
	string s, t;
	
	struct SAM{
		int tot = 1, lst = 1;
		struct node{
			int len, fa, ch[305];
		} tr[N << 1];
		int siz[N << 1];
		vector <int> g[N << 1];
		
		void extend(int c){
			int p = lst, np = lst = ++ tot;
			siz[np] = 1, tr[np].len = tr[p].len + 1;
			while (p && !tr[p].ch[c]) tr[p].ch[c] = np, p = tr[p].fa;
			if (!p) tr[np].fa = 1;
			else{
				int q = tr[p].ch[c];
				if (tr[q].len == tr[p].len + 1) tr[np].fa = q;
				else{
					int nq = ++ tot;
					tr[nq] = tr[q], tr[nq].len = tr[p].len + 1;
					tr[np].fa = tr[q].fa = nq;
					while (p && tr[p].ch[c] == q) tr[p].ch[c] = nq, p = tr[p].fa;
				}
			}
		}
		
		// sth.
	} sam;

	
	void init(){
	}
	void solve(){
		cin >> n >> m;
		for (int i = 1; i <= n; i ++ ){
			char c; cin >> c;
			s += c;
		}
		for (int i = 1; i <= m; i ++ ){
			char c; cin >> c;
			t += c;
		}
		
		for (auto i : s) sam.extend(i);
		
		int p = 1, res = 1;
		for (auto i : t){
			if (!sam.tr[p].ch[i]) res ++, p = 1;
			p = sam.tr[p].ch[i];
		}
		
		cout << res << "\n";
	}
	void single(){ init(), solve(); }
	void multi(){ init(); int T; cin >> T; while (T -- ) solve(); }
	void idmulti(){ init(); int id, T; cin >> id >> T; while (T -- ) solve(); }
};

signed main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	ARIS0_0::single();
}
// ARIS0_0 - 43
```
