智慧题。

### 思路：

看到 01 串和前缀相关，果断建 01Trie。

我们需要使得最终 Trie 树上每个叶子节点到根节点的路径上只有一个 end 标记。

考虑我们一次操作本质是在干什么：即将一个原来在 $u$ 点的 end 标记移动到 $lu$ 或者 $ru$（如果不存在则新建）。

于是容易想到动态规划，即设 $dp_u$ 表示若在 $u$ 处新放一个 end 标记，至少要多少次操作才可以移到叶子上且满足要求；考虑分类讨论：

- 若 $u$ 本身即为叶子，那么 $u$ 处必然原先就有一个 end 标记，于是可以新建 $lu, ru$，将原先的移到 $lu$，新放的移到 $ru$；于是 $dp_u = 2$。

- 若 $u$ 有一个儿子为空，那么可以将其新建出来，然后将 end 标记移到它上面；于是 $dp_u = 1$。

- 否则 end 标记可以推到左边或者右边，于是 $dp_u = min(dp_{lu}, dp_{ru}) + 1$。

然后我们自底向上考虑每个 end 标记，将它使用 $dp_u$ 的代价移下去，然后用它新建的点 $new$ 动态更新 $new$ 到 $u$ 路径上的 $dp$。

这样暴力去更新为什么是对的？你考虑最优策略必然是填满一个满二叉树而不是去再去开下一层，所以树高是 $\log n$ 的。

时间复杂度为 $O(n \log n + \sum |s_i|)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) ch[0][k]
#define rs(k) ch[1][k]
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
const int N = 2e6 + 10;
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
ll ans;
int n, cnt = 1;
int dp[N], siz[N], ch[2][N];
string s;
inline void insert(){
	int p = 1;
	int len = s.size();
	for(int i = 0; i < len; ++i){
		int c = s[i] - '0';
		if(!ch[c][p])
		  ch[c][p] = ++cnt;
		p = ch[c][p];
	}
	++siz[p];
}
inline void pushup(int k){
	if(!ls(k) && !rs(k))
	  dp[k] = 2;
	else if((!ls(k) && rs(k)) || (ls(k) && !rs(k)))
	  dp[k] = 1;
	else
	  dp[k] = min(dp[ls(k)], dp[rs(k)]) + 1;
}
inline void insert(int u){
	if(!ls(u) && !rs(u)){
		ls(u) = ++cnt;
		rs(u) = ++cnt;
		dp[ls(u)] = dp[rs(u)] = 2;
		pushup(u);
		return ;
	}
	if(!ls(u)){
		ls(u) = ++cnt;
		dp[ls(u)] = 2;
		pushup(u);
		return ;
	}
	if(!rs(u)){
		rs(u) = ++cnt;
		dp[rs(u)] = 2;
		pushup(u);
		return ;
	}
	if(dp[ls(u)] <= dp[rs(u)])
	  insert(ls(u));
	else
	  insert(rs(u));
	pushup(u);
}
inline void work(int u){
	if(ls(u))
	  work(ls(u));
	if(rs(u))
	  work(rs(u));
	if(!ls(u) && !rs(u)){
		--siz[u];
		dp[u] = 2;
	}
	else
	  pushup(u);
	while(siz[u]--){
		ans += dp[u];
		insert(u);
	}
}
bool End;
int main(){
//	freopen("id.in", "r", stdin);
//	freopen("id.out", "w", stdout);
	dp[0] = 1e9;
	n = read();
	for(int i = 1; i <= n; ++i){
		cin >> s;
		insert();
	}
	work(1);
	write(ans);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
