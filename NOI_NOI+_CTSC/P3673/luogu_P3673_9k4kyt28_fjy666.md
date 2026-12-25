麻了第一次写 6.18KB 的计数。。。

转化（内向）基环树森林是显然的。

设 $f_{i,j,k,l}$ 代表使用 $i$ 个 $1$，$j$ 个 $0$，在环上有 $k$ 个点，这 $k$ 个点的入度总和为 $l$（必须是单棵基环树，不是基环树森林）。

先考虑如何计算答案。

令 $sb_{i,j}$ 为使用 $i$ 个 $1$，$j$ 个 $0$，则 $sb_{i,j} = \sum\sum f_{i,j,k,l}$。

然后设 $ans_{i,j}$ 表示使用 $i$ 个 $1$，$j$ 个 $0$ 的答案（这里允许是基环数森林）。

套路的钦定一个点必须被选，我们有

$ans_{i,j}=\begin{cases} \sum{ans_{i-k-1,j-l}\times sb_{k+1,l}\times \binom{i-1}{k-1}\times\binom{j}{l}},i>0\\
\sum{ans_{i-k,j-l-1}\times sb_{k,l + 1}\times \binom{i}{k}\times\binom{j-1}{l-1}},i=0\end{cases}$

考虑如何计算 $f$。

新加的点有一下几种情况？
1. 在环上，且环长度 $\ge 2$。
2. 在环上，且环长度 $=1$（有根树计数，需要预处理）
3. 指向环中某个点
4. 指向环外某个点

这些情况都需要枚举新加的点的度数，复杂度 $\mathcal{O}(n^5)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define _rep(i_,a_,b_) for(int i_ = (a_); i_ <= (b_); ++i_)
#define mid ((L+R) >> 1)
#define multiCase() int testCnt = in(); _rep(curCase,1,testCnt)
#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif
using ll = long long;
using pii = pair<int,int>;

int in(void) { int x; scanf("%d", &x); return x; } ll inl(void) { ll x; scanf("%lld", &x); return x; }
void out(int x) { printf("%d ", x); } void outln(int x) { printf("%d\n", x); }
void out(ll x) { printf("%lld ", x); } void outln(ll x) { printf("%lld\n", x); }
template<typename T> void chkmax(T &a, const T &b) { a = max(a, b); } 
template<typename T> void chkmin(T &a, const T &b) { a = min(a, b); } 
const int kN = 55, p = 998244353;
int n, cnt0 = 0, cnt1 = 0;
int f[kN][kN][kN][kN], g[kN][kN][kN][kN];
int C[150][150], iv[150][150], pre[kN][kN];
int sb[kN][kN], ans[kN][kN];
char s[kN];
int main() {
	scanf("%s", s + 1);
	int n = strlen(s + 1); 
	_rep(i,1,n) 
		cnt0 += s[i] == '1', cnt1 += s[i] == '0';
	C[0][0] = 1;
	_rep(i,1,100) {
		C[i][0] = C[i][i] = 1;
		_rep(j,1,i - 1) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % p;
	}
	iv[1][1] = 1;
	_rep(i,1,100) {
		iv[i][0] = 1;
		if(i > 1) iv[i][1] = 1ll * (p - p / i) * iv[p % i][1] % p;
		_rep(j,2,100) iv[i][j] = 1ll * iv[i][j - 1] * iv[i][1] % p; 
	}
	_rep(i,0,100) iv[0][i] = 1;
	pre[1][0] = 1;
	_rep(i,2,50) {
		_rep(j,0,i - 1) {
			//枚举新加入的点的度数
			int &cur = pre[i][j];
			if(j > 0) {
			//case 1 直接指向根节点
				_rep(ind,0,i) if(j - 1 + ind <= 50) 
					cur = (cur + 1ll * C[j - 1 + ind][ind] * pre[i - 1][j - 1 + ind] % p) % p;
			//case 2 
				if(i == 4 && j == 1) debug("cur = %d\n", cur);
				_rep(ind,0,i) if(j + ind <= 50)
					cur = (cur + 1ll * C[j - 1 + ind][ind] * pre[i - 1][j + ind] % p * (i - 2) % p) % p;
				if(i == 4 && j == 1) debug("cur = %d\n", cur);
			}
		}
	}
	_rep(i,0,n) _rep(j,0,i)	debug("pre[%d][%d] = %d\n", i, j, pre[i][j]);
	debug("Finish initalizing.\n");
	// f[0][0][0][0] = 1;
	f[1][0][1][0] = g[0][1][1][0] = 1;
	// f[x][y][z][w] = F{<< >>}
	_rep(i,0,cnt0) _rep(j,0,cnt1) _rep(k,1,i + j) _rep(l,0,i + j) {
		if(!i && !j) continue;
		if((i == 1 && j == 0) || (i == 0 && j == 1)) continue;
		int tot = i + j, off_ring = tot - k;
		int &F = f[i][j][k][l], &G = g[i][j][k][l];
		if(i) { //考虑最后插入的点是一个【白色】点
			//Case 1：在环上
			if(k > 1) {
				//原来就有环
				//入度为 0
				F = (F + 1ll * f[i - 1][j][k - 1][l] * (k - 1) % p) % p;
				G = (G + 1ll * g[i - 1][j][k - 1][l] * (k - 1) % p) % p;
				//入度 > 0
				_rep(ind,1,l) {
					F = (F + 1ll * (k - 1) * f[i - 1][j][k - 1][l] % p
					* C[l][ind] % p * iv[k - 1][ind] % p) % p;
					G = (G + 1ll * (k - 1) * g[i - 1][j][k - 1][l] % p
					* C[l][ind] % p * iv[k - 1][ind] % p) % p;
				}
			} else if(k == 1) F = (F + pre[tot][l]) % p;
			if(i == 1 && j == 3 && k == 1 && l == 1) {
				debug("F = %d\n", F);
			}
			//Case 2：指向一个不在环上的节点
			//枚举入度
			if(off_ring > 1 && l > 0) { //首先X是一个不在环上的节点，且还有至少一个不在环上的节点
				_rep(ind,0,tot) if(l + ind <= n) {
					F = (F + 1ll * (off_ring - 1) * f[i - 1][j][k][l + ind] % p * C[l + ind - 1][ind] % p
					* iv[k][ind] % p) % p;
					G = (G + 1ll * (off_ring - 1) * g[i - 1][j][k][l + ind] % p * C[l + ind - 1][ind] % p
					* iv[k][ind] % p) % p;
				}
			}
			//Case 3：指向一个在环上的节点
			if(l >= 1) _rep(ind,0,tot) if(l - 1 + ind <= n) {
				int previous = l - 1 + ind;
				F = (F + 1ll * k * f[i - 1][j][k][previous] % p * C[previous][ind] % p
				* iv[k][ind] % p) % p;
				G = (G + 1ll * k * g[i - 1][j][k][previous] % p * C[previous][ind] % p
				* iv[k][ind] % p) % p;
			}
		} else {//考虑最后插入的点是一个【黑色】点
			//Case 1：在环上
			if(k > 1) {
				//原来就有环
				//入度为 0
				F = (F + 1ll * g[i][j - 1][k - 1][l] * (k - 1) % p) % p;
				G = (G + 1ll * f[i][j - 1][k - 1][l] * (k - 1) % p) % p;
				//入度 > 0
				_rep(ind,1,l) {
					F = (F + 1ll * (k - 1) * g[i][j - 1][k - 1][l] % p
					* C[l][ind] % p * iv[k - 1][ind] % p) % p;
					G = (G + 1ll * (k - 1) * f[i][j - 1][k - 1][l] % p
					* C[l][ind] % p * iv[k - 1][ind] % p) % p;
					if(i == 2 && j == 2 && k == 2 && l == 1) {
						debug("ind=%d %d\n", ind, F);
					}
				}
			} else if(k == 1) G = (G + pre[tot][l]) % p;
			//Case 2：指向一个不在环上的节点
			//枚举入度
			if(off_ring > 1 && l > 0) { //首先X是一个不在环上的节点，且还有至少一个不在环上的节点
				_rep(ind,0,tot) if(l + ind <= n)  {
					F = (F + 1ll * (off_ring - 1) * f[i][j - 1][k][l + ind] % p * C[l + ind - 1][ind] % p
					* iv[k][ind] % p) % p;
					G = (G + 1ll * (off_ring - 1) * g[i][j - 1][k][l + ind] % p * C[l + ind - 1][ind] % p
					* iv[k][ind] % p) % p;
				}
			}
			//Case 3：指向一个在环上的节点
			if(l >= 1) _rep(ind,0,tot) if(l - 1 + ind <= n)  {
				int previous = l - 1 + ind;
				F = (F + 1ll * k * f[i][j - 1][k][previous] % p * C[previous][ind] % p
				* iv[k][ind] % p) % p;
				G = (G + 1ll * k * g[i][j - 1][k][previous] % p * C[previous][ind] % p
				* iv[k][ind] % p) % p;
			}
		}
		debug("f[%d][%d][%d][%d] = %d\n", i, j, k, l, f[i][j][k][l]);
		// debug("g[%d][%d][%d][%d] = %d\n", i, j, k, l, g[i][j][k][l]);
	}
	_rep(i,0,cnt0) _rep(j,0,cnt1) {
		_rep(k,1,i + j) _rep(l,0,i + j)
			sb[i][j] = (sb[i][j] + f[i][j][k][l]) % p;
		debug("sb[%d][%d] = %d\n", i, j, sb[i][j]);
	}
	ans[0][0] = 1;
	_rep(i,0,cnt0) _rep(j,0,cnt1) if(i + j) {
		if(i) {
			_rep(k,0,i - 1) _rep(l,0,j) {
				ans[i][j] = (ans[i][j] + 1ll * ans[i - k - 1][j - l] * C[i - 1][k] % p * C[j][l] % p * sb[k + 1][l] % p) % p;
				debug("k=%d, l=%d, ans[%d][%d] = %d\n", k, l, i, j, ans[i][j]);
			}
		} else {
			_rep(k,0,i) _rep(l,0,j - 1) {
				ans[i][j] = (ans[i][j] + 1ll * ans[i - k][j - l - 1] * C[i][k] % p * C[j - 1][l] % p * sb[k][l + 1] % p) % p;
			}
		}
		debug("ans[%d][%d] = %d\n", i, j, ans[i][j]);
	}
	outln(ans[cnt0][cnt1]);
	return 0;
}

/* 
a list of keywords
clear empty push_back pop_back push pop top front back
emplace_back emplace push_front pop_front insert erase
find count set reset bitset map vector string multiset
first second iterator prev next deque multimap reverse
sort begin end list modify query init check calc prime
putchar getchar puts scanf printf max min swap replace
make_pair make_tuple numeric_limits auto function null
*/
```
