# 题意
给出 $n$ 个字符串 $s_i$ 和 $C,P$，求解：
$$
\sum_{i=1}^n \sum_{j=1}^n C^{\left|LCPS\left(s_i, s_j\right)\right|} \bmod{P}
$$
# 做法
本文不讲解思考路径。  


首先看见多个串匹配开头结尾的问题立马考虑到自动机，因为要求解前缀后缀所以考虑 ACAM，因为后缀不好直接计算所以有一个很暴力的思路，对于每一个串，不断跳他的 fail，直到根节点，并且因为每一个现在所在的节点都是原来字符串的后缀，所以他的子树中的字符串都拥有他的一个后缀的前缀，那这样就可以找到一个及其暴力的方法。  
但是通过手模样例找到一个 hack，如果暴力寻找可能出现重复的匹配，这种情况下应当将所有的标记都设置为一次性的，那么就需要使用数据结构维护，因为我们要维护区间推平，整体恢复和区间求和，所以直接用线段树把 ACAM 拍扁然后上线段树就行。

# 代码
```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <vector>
#include <cmath>
#include <queue>
#include <stack>
#define ll long long
#define pb push_back

using namespace std;
const int N = 3e6 + 9;
ll n, c, mod, ksm[N], cnt, dep[N], Id[N];
int dfn[N], siz[N], pos[N];
vector <int> vec[N];

struct ACAM {
	int son[26], fail, flag;
	#define son(x, i) tr[x].son[i]
	#define fail(x) tr[x].fail	
}tr[N];

inline void Insert(string str, int x) {
	int now = 0;
	dep[now] = 0;
	for (auto i: str) {
		int p = i - 'a';
		if (!son(now, p)){
			son(now, p) = ++ cnt;
			vec[now].pb(cnt);
			dep[cnt] = dep[now] + 1;
		}
		now = son(now, p);
	}
	tr[now].flag ++;
	pos[x] = now;
	
	return void();
}
inline void getfail() {
	queue <int> que;
	for (int i = 0; i< 26; i ++) {
		if (!son(0, i)) continue;
		que.push(son(0, i));
	}
	
	while (que.size()) {
		int now = que.front();
		que.pop();
		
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

int idcnt;
inline void Dfs(int now) {
	siz[now] = 1;
	dfn[now] = ++idcnt;
	Id[idcnt] = tr[now].flag;
	for (auto i: vec[now]) {
		Dfs(i);
		siz[now] += siz[i];
	} 
}

//sum1 : history ,sum2 : now
struct node {ll sum1, sum2, tag;};
struct SGT {
	#define lson(x) x << 1
	#define rson(x) x << 1 | 1
	
	node tr[N << 2];
	
	inline void pushup(int id) {
		tr[id].sum1 = tr[lson(id)].sum1 + tr[rson(id)].sum1;
		tr[id].sum2 = tr[lson(id)].sum2 + tr[rson(id)].sum2;
	}
	
	inline void build (int id, int l, int r) {
		tr[id].tag = -1;
		if (l == r){
			tr[id].sum1 = Id[l];
			tr[id].sum2 = tr[id].sum1;
			return void();
		}
		
		int mid = l + r >> 1;
		build(lson(id), l, mid);
		build(rson(id), mid + 1, r);
		
		pushup(id);
		return void();
	} 
	
	inline void pushdown(int id) {
		if (tr[id].tag < 0) return void();
		tr[lson(id)].sum2 = tr[id].tag * tr[lson(id)].sum1;
		tr[rson(id)].sum2 = tr[id].tag * tr[rson(id)].sum1;
		tr[lson(id)].tag = tr[id].tag;
		tr[rson(id)].tag = tr[id].tag;
		tr[id].tag = -1;
		return void();
	}
	
	inline int query(int id, int l, int r, int lt, int rt) {
		if (tr[id].tag == 0) return 0;
		if (lt >= l && rt <= r){
			tr[id].tag = 0;
			int x = tr[id].sum2;
			tr[id].sum2 = 0;
			return x;
		}
		pushdown(id);
		
		int mid = lt + rt >> 1, ans = 0;
		if (r <= mid) ans = query(lson(id), l, r, lt, mid);
		else if (l > mid) ans = query(rson(id), l, r, mid + 1, rt);
		else {
			int ans1 = query(lson(id), l, r, lt, mid);
			int ans2 = query(rson(id), l, r, mid + 1, rt);
			ans = ans1 + ans2;
		}
		pushup(id);
		return ans;
	}
}seg;

int main() {
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin >> n >> c >> mod;
	ksm[0] = 1;
	for (int i = 1; i < N; i ++)
		ksm[i] = ksm[i - 1] * c % mod;
	
	for (int i = 1; i <= n; i ++) {
		string src;
		cin >> src;
		Insert(src, i);
	}
	getfail(); Dfs(0);
	seg.build(1, 1, idcnt);
	
	ll ans = 0;
	for (int i = 1; i <= n; i ++) {
		int now = pos[i];
		ll sum = 0;
		for (int j = now; 1; j = fail(j)) {
			int rt = dfn[j] + siz[j] - 1;
			ll tmp = ksm[dep[j]], tmp2 = seg.query(1, dfn[j], rt, 1, idcnt);
			tmp = tmp * tmp2 % mod;
			ans += tmp;ans %= mod;
			sum += tmp;sum %= mod;
			if (!j) break;
		}
		seg.tr[1].tag = 1;
		seg.tr[1].sum2 = seg.tr[1].sum1;
	}
	cout << ans;
	
	return 0;
} 

```
