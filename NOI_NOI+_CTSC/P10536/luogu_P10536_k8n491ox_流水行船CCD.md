出题人题解。提供一种在线且空间消耗较小的做法。虽然此题可以被线段树合并暴切。

## Subtask 0

很简单，按照题意模拟，树状数组优化后 $O(n \log n)$ 求最长不下降子序列。

$O(n^3 \log n)$

## Subtask 1

发现最优序列一定是到叶子的。则总共只会有 $O(n^2)$ 条序列，稍微优化一下转移顺序（从叶子到当前点），维护增量，可以做到 $O(n^2)$。

## Subtask 2

题目说 $P_i = 0$，其实就是问你每一个点从它到子树中任意一点的路径转换为序列后最长不下降子序列长度的最大值。

考虑 DP ~~这不是废话~~。

设 $f_{x,j}$  表示 $x$ 为子树的根时以 $j$ 字符结尾的最长不下降子序列长度的最大值，$x$ 结点的字符为 $c_x$。

$$ f_{x,j} = \left\{\begin{matrix} 
  \max\{v \in son_x | f_{v,j}\} \quad (j \ne c_x)\\  
  \max\{v \in son_x | \max\{c_x \le j | f_{v,j}\}\} + 1\quad (j = c_x)
\end{matrix}\right.$$

由于值域只有 $26$ 个字母，直接枚举，用后缀和快速更新第二种情况，可以做到 $O(n |\Sigma|)$。

## Subtask 3

仍然在 DP 的思路上优化，因为该 DP 方程的转移是接近 $O(1)$ 的，十分快速。

因为题目实际上就是忽略了一部分点，剩下了 $x$ 和其所有 $P_x$ 级儿子构成的序列。瓶颈在于要快速统计所有 $P_x$ 级儿子的贡献，所有的 $P_x$ 级儿子深度相同，考虑转为 BFS 序上一个连续区间的贡献。

先随便找到该点的任意一个 $P_x$ 级儿子，这里可以使用倍增往子树深度最大的儿子跳。用这个儿子把 BFS 序上 $P_x$ 级儿子的区间划分为两个，每一个都有单调性：长度越小越有可能是 $P_x$ 级儿子构成的区间，这里使用二分求解，判断时只需要看 $mid$ 的 $P_x$ 级祖先是不是 $x$ 即可，可以使用长链剖分 $O(1)$ 求 $k$ 级祖先。当然，可以直接使用三分求出区间。

求出 BFS 序区间 $[L,R]$ 后，发现当前结点的用权值 $j$ 更新答案仅可能是区间中的 $\max\{L \le i \le R | f_{i,j} \}$ 产生的贡献，因此用一个以 BFS 序为下标线段树维护 DP 数组，求区间最值即可。

## 空间线性做法

如果你将标程中 $k$ 级祖先部分改为重剖跳祖先，求出任意一个 $k$ 级儿子时往当前点所在长链上直接跳。（这个可以通过长儿子优先的 DFN 序 $O(1)$ 跳）那么本题所有倍增数组和梯子表均被消除，可以做到空间 $O(n)$。

### 扩展

根据 耳朵龙 大佬的爆标做法，在字符集为 $100000$ 时，将数组替换为动态开点值域线段树，即可做到 $O(n \log n \log V)$ 的在线回答询问，虽然常数和码长都会非常大。

## AC Code

```cpp
#include <bits/stdc++.h>

#define FAST_IO_OPEN

#define REP(i, l, r) for (int i=l;i<=r;++i)
#define rep(i, l, r) for (int i=l;i<r;++i)
#define PER(i, l, r) for (int i=l;i>=r;--i)
#define per(i, l, r) for (int i=l;i>r;--i)

typedef long long ll;
typedef unsigned long long ull;
using namespace std;

#ifdef FAST_IO_OPEN
namespace fast_IO {
#define FAST_IO
#define IOSIZE (1<<20)
	char ibuf[IOSIZE], obuf[IOSIZE];
	char *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#ifdef ONLINE_JUDGE
#define getchar()((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x)((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#endif
#define isdigit(ch)(ch>47&&ch<58)
#define isspace(ch)(ch<33)
	
	template<typename T>
	inline T read() {
		T s = 0;
		int w = 1;
		char ch;
		while (ch = getchar(), !isdigit(ch) and (ch != EOF))if (ch == '-')w = -1;
		if (ch == EOF)return false;
		while (isdigit(ch))s = s * 10 + ch - 48, ch = getchar();
		return s * w;
	}
	
	template<typename T>
	inline bool read(T &s) {
		s = 0;
		int w = 1;
		char ch;
		while (ch = getchar(), !isdigit(ch) and (ch != EOF))if (ch == '-')w = -1;
		if (ch == EOF)return false;
		while (isdigit(ch))s = s * 10 + ch - 48, ch = getchar();
		return s *= w, true;
	}
	
	inline bool read(char &s) {
		while (s = getchar(), isspace(s));
		return true;
	}
	
	inline bool read(char *s) {
		char ch;
		while (ch = getchar(), isspace(ch));
		if (ch == EOF)return false;
		while (!isspace(ch))*s++ = ch, ch = getchar();
		*s = '\000';
		return true;
	}
	
	template<typename T>
	inline void print(T x) {
		if (x < 0)putchar('-'), x = -x;
		if (x > 9)print(x / 10);
		putchar(x % 10 + 48);
	}
	
	inline void print(char x) {
		putchar(x);
	}
	
	inline void print(char *x) {
		while (*x)putchar(*x++);
	}
	
	inline void print(const char *x) {
		for (int i = 0; x[i]; i++)putchar(x[i]);
	}
	
	inline bool read(std::string &s) {
		s = "";
		char ch;
		while (ch = getchar(), isspace(ch));
		if (ch == EOF)return false;
		while (!isspace(ch))s += ch, ch = getchar();
		return true;
	}
	
	inline void print(std::string x) {
		for (int i = 0, n = x.size(); i < n; i++)putchar(x[i]);
	}
	
	template<typename T, typename...T1>
	inline int read(T &a, T1 &...other) {
		return read(a) + read(other...);
	}
	
	template<typename T, typename...T1>
	inline void print(T a, T1...other) {
		print(a);
		print(other...);
	}
	
	struct Fast_IO {
		~Fast_IO() {
			fwrite(obuf, p3 - obuf, 1, stdout);
		}
	} io;
	
	template<typename T>
	Fast_IO &operator>>(Fast_IO &io, T &b) {
		return read(b), io;
	}
	
	template<typename T>
	Fast_IO &operator<<(Fast_IO &io, T b) {
		return print(b), io;
	}
}
using namespace fast_IO;

#endif

const int N = 2e5 + 7;
const int inf = 1e9 + 7;

namespace clion {
	int n;
	int P[N], val[N], Ans[N];
	vector<int> NTT[N], lis[N];//树 & 梯子表
	int dep[N], madep[N], son[N][20], fa[N][20], lg2[N];
	int bfn[N], ide[N], bfn_cnt = 0, dfn[N], id[N], len[N], belong[N], dfn_cnt = 0;
	string Str;
	
	void dfs1(int x, int d, int f) {//长链剖分 dfs1
		fa[x][0] = f;
		dep[x] = madep[x] = d;
		for (auto v : NTT[x]) {
			if (v == f)continue;
			dfs1(v, d + 1, x);
			if (madep[x] < madep[v]) {
				madep[x] = madep[v];
				son[x][0] = v;
			}
		}
	}
	
	void dfs2(int x, int top) {//长链剖分 dfs2 求出 dfn 序
		dfn[x] = ++dfn_cnt;
		id[dfn_cnt] = x;
		belong[x] = top;
		++len[top];
		if (son[x][0])dfs2(son[x][0], top);
		for (auto v : NTT[x]) {
			if (v == fa[x][0] || v == son[x][0])continue;
			dfs2(v, v);
		}
	}
	
	queue<int> q;
	
	void BFS() {//求出 BFN 序
		q.push(1);
		while (!q.empty()) {
			int x = q.front();
			q.pop();
			bfn[x] = ++bfn_cnt;
			ide[bfn_cnt] = x;
			for (auto v : NTT[x]) {
				if (v == fa[x][0])continue;
				q.push(v);
			}
		}
	}
	
	inline int getfa(int x, int kth) {//求出 k 级祖先。
		if (!kth) return x;
		if (kth >= dep[x]) return 0;
		x = fa[x][lg2[kth]];
		kth -= (1 << lg2[kth]);
		if (!kth) return x;//如果已经到了
		int f = belong[x], kin = dep[x] - dep[f];
		if (kth <= kin) {//祖先在长链上
			x = id[dfn[x] - kth];//直接用 dfn 来跳
		} else {//查梯子表
			kth -= kin;
			x = lis[f][kth];
		}
		return x;
	}
	
	inline int getson(int x, int k) {//求出任意一个 k 级儿子。
		for (int len = k, i = 0; len; ++i, len >>= 1)
			if (len & 1)x = son[x][i];
		return x;
	}
	
	struct Node {
		int tmp[27];//以该字符结尾的最长不下降子序列长度。
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
		
		Node() {
			memset(tmp, 0, sizeof(tmp));
		}
	} tr[N << 1];
	
	inline Node merge(Node l, Node r) {
		Node res;
		REP(i, 1, 26)res.tmp[i] = max(l.tmp[i], r.tmp[i]);
		return res;
	}
	
	inline void PushUp(int x) {
		while (x >> 1) {
			x >>= 1;
			tr[x] = merge(tr[ls(x)], tr[rs(x)]);
		}
	}
	
	inline int AskNode(int x, int l, int r, int now) {
		if (l == r) return x;
		int mid = (l + r) >> 1;
		if (now <= mid)return AskNode(ls(x), l, mid, now);
		else return AskNode(rs(x), mid + 1, r, now);
	}
	
	inline Node Query(int x, int l, int r, int L, int R) {
		if (L <= l && r <= R) {
			return tr[x];
		}
		int mid = (l + r) >> 1;
		if (L <= mid && R <= mid)return Query(ls(x), l, mid, L, R);
		if (mid < R && mid < L)return Query(rs(x), mid + 1, r, L, R);
		return merge(Query(ls(x), l, mid, L, R), Query(rs(x), mid + 1, r, L, R));
	}
	
	int DP(int x) {//求出所有桶数组
		int Node = AskNode(1, 1, n, bfn[x]);
		for (auto v : NTT[x]) {
			if (v == fa[x][0])continue;
			int tNode = DP(v), Max = 0;
			PER(i, 26, 1) {
				Max = max(Max, tr[tNode].tmp[i]);
				if (i == val[x]) {
					tr[Node].tmp[i] = max(tr[Node].tmp[i], Max);
				} else {
					tr[Node].tmp[i] = max(tr[Node].tmp[i], tr[tNode].tmp[i]);
				}
			}
		}
		++tr[Node].tmp[val[x]];
		PushUp(Node);
		return Node;
	}
	
	signed main() {
		io >> n;
		lg2[0] = -1;
		REP(i, 1, n)lg2[i] = lg2[i >> 1] + 1;//log2(i)
		REP(i, 1, n)io >> P[i];
		io >> Str;
		REP(i, 0, n - 1)val[i + 1] = (int) (Str[i] - 'a' + 1);
		int x, y;
		REP(i, 2, n) {
			io >> x >> y;
			NTT[x].emplace_back(y);
			NTT[y].emplace_back(x);
		}
		
		dfs1(1, 1, 1);
		dfs2(1, 1);
		BFS();
		REP(j, 1, lg2[n])REP(i, 1, n)son[i][j] = son[son[i][j - 1]][j - 1];
		REP(j, 1, lg2[n])REP(i, 1, n)fa[i][j] = fa[fa[i][j - 1]][j - 1];
		REP(i, 1, n) {
			if (belong[i] == i) {//链头
				lis[i].reserve(len[i] + 7);
				lis[i][0] = i;
				REP(j, 1, len[i])lis[i][j] = fa[lis[i][j - 1]][0];//预处理梯子表
			}
		}
		DP(1);
//		Node _ = Query(1, 1, n, bfn[2], bfn[2]);
//		REP(i, 1, 26)io << _.tmp[i] << ' ';
//		io << '\n';
		REP(i, 1, n) {
			x = ide[i];
			if (P[x] > madep[x] - dep[x]) {//没有该点
				Ans[x] = 0;
				continue;
			}
			y = getson(x, P[x]);
//            io<<x<<"USE"<<P[x]<<" "<<y<<'\n';
			int L = 1, R = bfn[y], resL = bfn[y], resR = bfn[y];
			if (P[x]) {
//            	io<<L<<' '<<R<<'\n';
				while (L <= R) {
					int mid = (L + R) >> 1;
					if (getfa(ide[mid], P[x]) == x) {
						R = mid - 1;
						resL = mid;
					} else {
						L = mid + 1;
					}
				}
				L = bfn[y], R = n;
//				io<<L<<' '<<R<<'\n';
				while (L <= R) {
					int mid = (L + R) >> 1;
					if (getfa(ide[mid], P[x]) == x) {
						L = mid + 1;
						resR = mid;
					} else {
						R = mid - 1;
					}
				}
			}
//			io << x << ":" << resL << ' ' << resR << '\n';
//			Node _ = Query(1, 1, n, 4, 5);
//			REP(j, 1, 26)io << _.tmp[j] << ' ';
//			io << '\n';
//			_ = Query(1, 1, n, 4, 4);
//			REP(j, 1, 26)io << _.tmp[j] << ' ';
//			io << '\n';
//			_ = Query(1, 1, n, 5, 5);
//			REP(j, 1, 26)io << _.tmp[j] << ' ';
//			io << '\n';
			Node res = Query(1, 1, n, resL, resR);
//			REP(j, 1, 26)io << res.tmp[j] << ' ';
//			io << '\n';
			if (P[x]) {
				int Max = 0;
				PER(j, 26, val[x])Max = max(Max, res.tmp[j]);
				res.tmp[val[x]] = Max + 1;
//                io <<x<<":"<< val[x]<<" "<<Max + 1 << '\n';
			}
			int Max = 0;
			REP(j, 1, 26)Max = max(Max, res.tmp[j]);
			Ans[x] = Max;
		}
		REP(i, 1, n)io << Ans[i] << '\n';
		return 0;
	}
}

signed main() {
#ifndef FAST_IO
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
#endif
//	freopen("std.in", "r", stdin);
//	freopen("user.out", "w", stdout);
	clion::main();
	return 0;
}
```
