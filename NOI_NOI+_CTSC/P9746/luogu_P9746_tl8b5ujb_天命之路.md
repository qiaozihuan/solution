Update:

1. 修改了一处笔误
2. 将最后的吐槽由 $n^4$ 改为了 $n^7$，因为有复杂度上界 $n^6$ 的记搜通过了本题。

一道很好的区间  DP 题，如果能不那么卡常就更好了。/fn

下文设 $Q(a,b)$ 表示区间 $[a,b]$ 的异或和，并认为 $n$ 和值域 $V$ 同阶。

首先观察这个合并操作在干什么，发现每个时刻，序列中的数其实都对应着原序列的一段区间，这个数的值就是原序列上这段区间的异或和。而一次合并操作，相当于把相邻的若干个区间合并为一个区间。我们不妨建出一棵树，树上一个节点是一个区间，它的儿子是对它进行操作后合并起来的所有区间。树上的所有区间相互包含或不交，这启发我们使用区间 DP 刻画这棵树。

设 $dp_{i,j}$ 表示区间 $[i,j]$ 能否被缩为一个数，转移则枚举 $i \le a < b \le c < d \le j$，如果 $dp_{i,a},dp_{b,c},dp_{d,j}$ 都为真，且这三段的异或和为 $0$，那么 $dp_{i,j}$ 也为真。如何输出方案？我们考虑把那棵树建出来，即由区间 $ [i,j]$ 向 $[i,a],[b,c],[d,j]$ 连边，输出方案时一边 DFS，一边维护每个原序列中的位置在当前序列中的位置。DFS 时先递归儿子，再做自己代表的操作即可。

上述做法的 DP 是 $O(n^6)$ 的。如何优化？

初步想法是设 $p_{i,j,v}$ 表示是否存在 $i \le a \le b \le j$ 使得 $dp_{a,b}$ 为真且 $Q(a,b) = v$。求 $dp$ 数组时就只需要枚举 $a$ 和 $d$ 了。求 $p$ 数组时，只需让 $p_{i,j,v}$ 从 $p_{i+1,j,v}$ 和 $p_{i,j-1,v}$ 转移，再看区间 $[i,j]$是否能更新 $p$ 即可。这样 DP 可以做到 $O(n^4)$。已经能拿到比较可观的分数。

基于此还可以想到设 $q_{i,j,v}$ 表示是否存在 $i \le a < b \le c \le j$ 满足 $Q(i,a) \operatorname{xor} Q(b,c) = v$，且 $dp_{i,a}$ 和 $dp_{b,c}$ 均为真。这样，虽然可以 $O(n^3)$ 求出 DP 数组，但是 $q$ 数组本身的维护就是 $O(n^4)$ 的。

上述做法更大的问题是，空间复杂度是 $O(n^3)$ 的。

我们发现 $p$ 和 $q$ 只是在维护可行性而已，$i$ 和 $j$ 的限制又不是很严，这启发我们不去记录对于某个 $(i,j,v)$ 的可行性，而是直接记录使得 $p_{i,j,v}$ 为真的最小的 $j$！

于是我们重新定义 $p$ 数组和 $q$ 数组。设 $p_{i,v}$ 表示使得原来 $p_{i,j,v}$ 为真的最小的 $j$，$q_{i,v}$ 同理。那么，假设我们此时知道一个区间 $[a,b]$ 的 DP 值为真，如何更新 $p$ 和 $q$？我们只需枚举 $i \in [1,a]$，将 $p_{i,Q(a,b)}$ 与 $b$ 取 $\min$ 即可。至于 $q$ 数组，我们枚举 $w \in [0,V]$，用 $p_{b + 1,w}$ 来更新 $q_{a,w \operatorname{xor} Q(a,b)}$ 即可。

注意在这题中，区间 DP 的转移顺序应该是倒序枚举左端点，然后正序枚举右端点，而非像一般的区间 DP 一样先枚举区间长度。因为本题中 $p$ 和 $q$ 的转移依赖于在其右边的 $dp$ 和 $p$，跟区间长度没有什么关系，所以要用这种顺序保证转移正确。

注意，由于本题要输出方案，$p$ 数组和 $q$ 数组也要记录方案。

于是本题就做完了，时间复杂度 $O(Tn^3)$，空间复杂度 $O(n^2)$。

顺便吐糟一句：不知道出题人放 $T \le 20$ 有什么意义，难道把 $T$ 出小了还能把 $n^7$ 放过去吗。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef pair<int,int> pii;
typedef pair<int,pii> State;
typedef array<int,3> Ar3;
typedef pair<int,array<int,2> > St2;
typedef unsigned short u16;
#define FI first
#define SE second
#define mkp make_pair
const int N = 5e2 + 5,Sz = 512;
template<typename T> inline void ckmin(T &x,const T &y) { if(y.FI < x.FI) x = y;}
template<typename T> inline void ckmax(T &x,const T &y) { if(x.FI < y.FI) x = y;}
int n,a[N],m;
bool dp[N][N];
u16 rlen[N][N];
u16 xsum[N];
inline int Id(int i,int j) { return (i - 1) * n + j - 1;}
inline pii Revid(int x) { return mkp(x / n + 1,x % n + 1);}
inline u16 Qxor(const u16 &l,const u16 &r) { return xsum[r] ^ xsum[l - 1];}
vector<int> G[N * N];
u16 pos[N];
vector<tuple<u16,u16,u16> > Ans;
void dfs(int x) {
	int L,R;
	std::tie(L,R) = Revid(x);
	if(L == R) return;
	for(auto y : G[x]) dfs(y);
	Ans.emplace_back(pos[Revid(G[x][0]).FI],pos[Revid(G[x][1]).FI],pos[Revid(G[x][2]).FI]);
	for(int i = R + 1;i <= n;i++) pos[i] -= rlen[L][R];
}
pair<u16,u16> pk1[N][Sz];
pair<u16,u16> pk3[N][Sz];
vector<int> usd[N];
inline void Trans(u16 i,u16 j) {
	auto Giv = [&](const u16 &a,const u16 &b,const u16 &c,const u16 &d) {
			G[Id(i,j)].push_back(Id(i,a));
			G[Id(i,j)].push_back(Id(b,c));
			G[Id(i,j)].push_back(Id(d,j));
			rlen[i][j] = b - a - 1 + d - c - 1 + 2;
			dp[i][j] = true;usd[j].push_back(i);
	};
	// for(u16 d = i + 2;d <= j;d++) 
	for(auto d : usd[j])
		if(d >= i && dp[d][j] && pk3[i][Qxor(d,j)].FI < d) {
			u16 a = pk3[i][Qxor(d,j)].SE;
			u16 b,c;std::tie(c,b) = pk1[a+1][Qxor(d,j) ^ Qxor(i,a)];
			Giv(a,b,c,d);
			return;
		}
		
}
inline void Update(u16 st) {
	for(u16 len = 1;len + st - 1 <= n;len++) {
		u16 ed = st + len - 1;
		Trans(st,ed);
		if(dp[st][ed]) {
			u16 val = Qxor(st,ed);
			ckmin(pk1[st][val],mkp(ed,st));
			for(u16 i = 1;i <= st;i++) 
				ckmin(pk1[i][val],mkp(ed,st));
			if(ed < n)
			for(u16 v = 0;v <= m;v++)  
				ckmin(pk3[st][val ^ v],mkp(pk1[ed + 1][v].FI,ed));
			
		}
	}
}

inline void work() {
	cin >> n;m = 0;
	for(u16 i = 1;i <= n;i++) cin >> a[i],xsum[i] = xsum[i - 1] ^ a[i],m = max(m,a[i]);
	m = 1 << __lg(m) + 1;
	for(u16 i = 1;i <= n;i++) usd[i].clear();
	for(u16 i = 1;i <= n;i++) 
		for(u16 j = i;j <= n;j++) 
			dp[i][j] = 0,G[Id(i,j)].clear();
	for(u16 i = 1;i <= n;i++)
		for(u16 v = 0;v <= m;v++)
			pk1[i][v] = mkp(1e9,0),pk3[i][v] = mkp(1e9,0);

	for(u16 i = 1;i <= n;i++) dp[i][i] = 1,usd[i].push_back(i);
	for(u16 i = n;i >= 1;i--) Update(i);
	// cerr << "clock:" << 1.0 * clock() / CLOCKS_PER_SEC << endl;

	if(!dp[1][n]) return puts("Shuiniao"),void();
	puts("Huoyu");
	for(u16 i = 1;i <= n;i++) pos[i] = i;
	Ans.clear();
	dfs(Id(1,n));
	cout << Ans.size() << endl;
	// printf("%d\n",(int)Ans.size());
	for(auto [x,y,z] : Ans)
		cout << x << ' ' << y << ' ' << z << endl;
		// printf("%d %d %d\n",x,y,z);
	cerr << "clock:" << 1.0 * clock() / CLOCKS_PER_SEC << endl;

}
int main() {
	freopen("tmp.in","r",stdin);
	freopen("tmp.out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0);cout.tie(0);
	int T;
	cin >> T;
	while(T--) work();
	return 0;
}
/*
1
5
68 33 188 32 100

Huoyu
1
1 4 5
*/
```
