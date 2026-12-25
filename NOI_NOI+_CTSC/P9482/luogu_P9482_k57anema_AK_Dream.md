分享一个我在考场上使用的压位 bitset 做法，不需要使用任何后缀或回文数据结构。

我们称一个长度为 $2l$ 的串 $t$ 合法当且仅当 $t[1:l]<R(t[l+1:2l])$。

定义 $F(i,j)$ 表示 $s[i:i+2j-1]$ 是否是一个合法的串，则一次询问 $i,r$ 相当于在求 $\sum\limits_{j=1}^{r} F(i,j)$。

对于 $F(i,j)$ 有：

$$F(i,j)=\begin{cases} 0 & s_{i} > s_{i+2j-1} \ \cup \ j=0 \\ 1 & s_i<s_{i+2j-1} \\ F(i+1,j-1) & s_{i} = s_{i+2j-1} \end{cases}$$

通过这个转移式就可以在 $O(n^2)$ 的时间复杂度内预处理出所有 $F(i,j)$ 从而解决原问题。

考虑将询问离线，对 $i$ 进行扫描线。

如果对于固定的 $i$ 将 $F(i,x)$ 看作一个关于 $x$ 的函数，那么可以发现从 $F(i+1,x)$ 转移到 $F(i,x)$ 时，需要先将整个函数左移一位，然后把所有满足 $s_i>s_{i+2j-1}$ 的位置 $j$ 设为 $0$，再把所有 $s_i<s_{i+2j-1}$ 的位置设为 $1$，显然可以使用 bitset 维护。注意奇偶位需要分开维护。

询问需要查询一个 bitset 前 $r$ 位中共有多少个 $1$，从方便程度和代码运行效率上考虑推荐手写 bitset。

复杂度 $O(\frac{n^2}{w})$，但由于奇偶位分开实际上 bitset 长度只有 $50000$，考场上我用 ull 实现 bitset，实际测试时最慢数据只跑了不到 0.7s。



代码相较其他做法应该比较简短。

```cpp
#include <bits/stdc++.h>
#define N 100005
#define pb push_back
#define fi first
#define se second
using namespace std;
typedef unsigned long long ull;

int n, m, MX, ans[N];
char s[N];
vector<pair<int,int> > qq[N];

struct bset {
	ull v[805];
	void clr() { memset(v,0,sizeof(v)); }
	void set1(int x) { v[x>>6] |= 1ull<<(x&63); }
	void mv1() {
		int p = 0;
		for (int i = 0; i <= MX; i++) {
			int c = v[i]>>63&1;
			v[i] = v[i]<<1|p; p = c;
		}
	}
	int cnt1(int k) {
		++k; int p = k>>6, q = k&63, r = 0;
		for (int i = 0; i < p; i++) r += __builtin_popcountll(v[i]);
		r += __builtin_popcountll(v[p]&((1ull<<q)-1));
		return r;
	}
} A[2][26], B[2][26], F;
void And(bset &p, bset &q, int k) {
	int u = k>>6, v = k&63;
	for (int i = 0; i <= MX; i++) {
		if (i+u > 790) break;
		ull nw = (q.v[i+u]>>v);
		if (v) nw |= (q.v[i+u+1]<<(64-v));
		p.v[i] &= ~nw;
	}
}
void Or(bset &p, bset &q, int k) {
	int u = k>>6, v = k&63;
	for (int i = 0; i <= MX; i++) {
		if (i+u > 790) break;
		ull nw = (q.v[i+u]>>v);
		if (v) nw |= (q.v[i+u+1]<<(64-v));
		p.v[i] |= nw;
	}
}

void solve() {
	scanf("%d %d %s", &n, &m, s+1);
	for (int i = 1; i <= n; i++) qq[i].clear();
	for (int i = 1; i <= m; i++) {
		int l, r; scanf("%d %d", &l, &r);
		qq[l].pb({r,i}); 
	}
	F.clr();
	for (int o:{0,1}) for (int i = 0; i < 26; i++) 
		A[o][i].clr(), B[o][i].clr();
	int t[2] = {50000,50000};
	for (int i = n-1; i; i--) {
		int o = i&1, c = s[i+1]-'a';
		MX = (n-i+1)>>7; F.mv1(); --t[o];
		for (int j = 0; j < c; j++) A[o][j].set1(t[o]+1);
		for (int j = c+1; j < 26; j++) B[o][j].set1(t[o]+1);
		c = s[i]-'a';
		if (c > 0) And(F, B[o][c], t[o]);
		if (c+1 < 26) Or(F, A[o][c], t[o]); 
		for (auto e : qq[i]) ans[e.se] = F.cnt1(e.fi);
	}
	for (int i = 1; i <= m; i++) printf("%d\n", ans[i]);
}

int main() {
	int ID, ttt; scanf("%d %d", &ID, &ttt);
	while (ttt--) solve(); 
	return 0;
} 
```
