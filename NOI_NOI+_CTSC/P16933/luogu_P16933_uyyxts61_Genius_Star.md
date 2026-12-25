奶龙题。

### 题意：

给定长度为 $n$ 的字符串 $s$（只含小写字母）和整数 $k$。

选取 $k$ 个**相同的子串**（允许重叠），设子串为 $t$，其起始位置分别为 $p_1 < p_2 < \dots < p_k$，则得分为  
$$
 (k - 1)|t| - (p_k - p_1).
$$  
若不选取任何子串，得分为 $0$；求可能的最大得分。

### 思路：

先建 SAM，那么对于 SAM 上一个节点对应的所有字符串，因为它们 $\operatorname{endpos}$ 相同，肯定是选择最长的最优。

要使得得分最大，即 $p_k - p_1$ 要最小，而起始位置的差显然等于结束位置的差；那么问题转化为对于 SAM 上一个点 $u$ 的 $\operatorname{endpos}$ 集合，选择其中 $k$ 个数（显然连续的一定不劣）的极差的最小值。

而一个点 $u$ 的 $\operatorname{endpos}$ 是由它的儿子们合并上来的，于是考虑启发式合并，你只需要支持往一个集合中插入数，查询选 $k$ 个数的极差的最小值。

这是简单的，插入 $v$ 的时候，把 $v$ 前面 $k$ 个和后面 $k$ 个在 $\operatorname{endpos}$ 中的数提出来，即可快速更新答案。

时间复杂度是 $O(nk \log n)$ 的。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 4e5 + 10; 
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, k;
char s[N];
namespace SAM{
	const int M = 26;
	struct State{
		int maxlen, link, ed;
		int nxt[M];
	}T[N];
	int cnt = 1, lst = 1;
	inline void insert(int c, int id){
		int now = ++cnt;
		T[now].maxlen = T[lst].maxlen + 1;
		T[now].ed = id;
		int u = lst;
		while(u && !T[u].nxt[c]){
			T[u].nxt[c] = now;
			u = T[u].link;
		}
		if(!u){
			T[now].link = 1;
			lst = now;
			return ; 
		}
		int v = T[u].nxt[c];
		if(T[v].maxlen == T[u].maxlen + 1){
			T[now].link = v;
			lst = now;
			return ;
		}
		int _new = ++cnt;
		T[_new] = T[v];
		T[_new].maxlen = T[u].maxlen + 1;
		while(u && T[u].nxt[c] == v){
			T[u].nxt[c] = _new;
			u = T[u].link;
		}
		T[now].link = T[v].link = _new;
		lst = now;
	}
	int ans = 0, len = 0;
	int h[N], p[N];
	vector<int> E[N];
	set<int> S[N];
	inline void insert(set<int> &S, int v, int &ans){
		if(S.count(v))
		  return ;
		if((int)S.size() + 1 < k){
			S.insert(v);
			return ; 
		}
		len = 0;
		auto itr = S.upper_bound(v), itl = itr;
		if(itl != S.begin()){
			--itl;
			int now = k;
			while(now--){
				h[++len] = (*itl);
				if(itl == S.begin())
				  break;
				--itl;
			}
			reverse(h + 1, h + len + 1);
		}
		h[++len] = v;
		int now = k;
		while(now-- && itr != S.end()){
			h[++len] = (*itr);
			++itr;
		}
		for(int i = 1; i + k - 1 <= len; ++i)
		  ans = min(ans, h[i + k - 1] - h[i]);
		S.insert(v);
	}
	inline void dfs(int u){
		p[u] = 1e9;
		if(T[u].ed)
		  insert(S[u], T[u].ed, p[u]);
		for(auto v : E[u]){
			dfs(v);
			p[u] = min(p[u], p[v]);
			if((int)S[u].size() < (int)S[v].size())
			  swap(S[u], S[v]);
			for(auto x : S[v])
			  insert(S[u], x, p[u]);
			S[v].clear();
		};
//		cerr << u << ' ' << T[u].ed << ' ' << T[u].maxlen << ' ' << p[u] << '\n';
//		cerr << "S: ";
//		for(auto x : S[u])
//		  cerr << x << ' ';
//		cerr << '\n';
		ans = max(ans, (k - 1) * T[u].maxlen - p[u]);
	}
	inline int solve(){
		for(int i = 2; i <= cnt; ++i)
		  E[T[i].link].push_back(i);
		dfs(1);
		return ans;
	}
}
bool End;
int main(){
	n = read(), k = read();
	scanf("%s", s + 1);
	for(int i = 1; i <= n; ++i)
	  SAM::insert(s[i] - 'a', i);
	write(SAM::solve());
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
