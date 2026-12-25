# 题意
给出一个匹配串，然后有很多个模式串，允许重叠，一个模式串只能放在匹配串上和他相匹配的位置，问至少要多少个模式串才能覆盖完全整个匹配串。
# 做法
意识到这是一个多模式串的匹配问题，考虑 AC 自动机。  
那么一个显然的贪心是暴力匹配，如果需要跳 fail 就将计数器增加，但是发现这样贪心正确性不能被保证，所以尝试在 AC 自动机上面 DP，但是发现空间时间仍然不允许，所以考虑在模式串上面 DP，现在终于允许了，考虑如何设置状态。  
$dp_i$ 表示模式串的前 $i$ 个字母被匹配了，那么对于一个匹配了 $[l,r]$ 的匹配串，那么 $dp_r = \min\limits_{j = l}^{r - 1} dp_j + 1$，这个东西发现可以通过 AC 自动机上面匹配找到，剩下的可以使用树状数组维护。
# 代码
```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <vector>
#include <stdio.h>
#include <cmath>
#include <queue>
#include <stack>
#define ll long long

using namespace std;
const int N = 3e5 + 9;
string src, s;
int n, cnt, dp[N];

inline void getmx(int &x, int y){return x = max(x, y), void();}
inline void getmn(int &x, int y){return x = min(x, y), void();}

struct ACAM {
	int son[26], fail, flag, len;
	#define son(x, i) tr[x].son[i]
	#define fail(x) tr[x].fail
}tr[N];

inline void Insert(string str) {
	int now = 0;
	for (auto i: str) {
		int p = i - 'a';
		if (!son(now, p))
			son(now, p) = ++ cnt;
		now = son(now, p);
	}
	tr[now].flag = 1;
	tr[now].len = str.size();
	return void();
}
inline void getfail() {
	queue <int> que;
	for (int i = 0; i < 26; i ++) {
		if (!son(0, i)) continue;
		que.push(son(0, i));
	}
	
	while (que.size()) {
		int now = que.front();
		que.pop();
		
		tr[now].flag |= tr[fail(now)].flag;
		getmx(tr[now].len, tr[fail(now)].len);
		
		for (int i = 0; i < 26; i ++) {
			if (!son(now, i)) {
				son(now, i) = son(fail(now), i);
			}else {
				fail(son(now, i)) = son(fail(now), i);
				que.push(son(now, i));
			}
		}
	}
}

struct SGT {
	
	#define lowbit(x) (x & (-x))
	int tr[N];
	
	inline void mem() {
		for (int i = 1; i <= src.size(); i ++)
			tr[i] = N;
	}	
	
	inline void change (int x, ll y) {
		for (; x; x -= lowbit(x)) 
			getmn(tr[x], y);
	}
	inline ll query(int x) {
		int sum = N;
		if (!x) return 0;
		for (; x <= src.size(); x += lowbit(x))
			getmn(sum, tr[x]);
		return sum;
	}
	
	#undef lowbit
}seg;

int main() {
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin >> n >> src;
	for (int i = 1; i <= n; i ++){
		cin >> s;
		Insert(s);
	}
	getfail();
	seg.mem();
	
	int now = 0;
	memset(dp, 0x3f, sizeof(dp));
	for (int i = 1; i <= src.size(); i ++) {
		int p = src[i - 1] - 'a';
		now = son(now, p);
//		cout << now << ' ' << tr[now].flag << endl;
		if (tr[now].flag){
//			cout << now << ' ' << tr[now].len << endl;
			dp[i] = seg.query(i - tr[now].len) + 1;
			seg.change(i, dp[i]);
		}
//		cout << i << ' ' << dp[i] << endl;
	}
	if (dp[src.size()] > src.size())
		cout << -1;
	else cout << dp[src.size()];
	return 0;
}

```
