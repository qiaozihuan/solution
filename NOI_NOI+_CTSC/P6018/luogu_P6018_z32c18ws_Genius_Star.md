[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/18815039)

### 思路：

对于这种邻域问题，lxl 说过维护父亲一定死；于是考虑使用某种数据结构对每个点维护其所有儿子的信息；查询时通过这个数据结构快速算出儿子的贡献后再特殊加上父亲的贡献即可。

考虑这个数据结构需要支持什么？

- 插入，删除。

- 全局 $+1$。

- 全局异或和。

有异或相关，考虑使用 01trie，但是有全局 $+1$，故考虑从低位到高位建树。

对于一个点 $u$，表示一个前缀形态 $S$（设长度为 $len$），我们设：

- `siz[u]` 表示有多少个插入进来的数前缀形态是 $u$。

- `ch[u][0/1]` 表示 $S$ 末尾添上 $0/1$ 后的形态编号。

- 同时维护 `xor[u]` 表示若只考虑 $u$ 子树内的点的异或和，即只考虑所有前缀形态为 $S$ 的数的异或和中 $> len$ 的位，即将第 $len + 1$ 位看作第 $0$ 位来做。

因为 01trie 是二叉树的结构，和线段树类似，于是考虑仿照线段树通过儿子上传合并信息：

- $siz_u = siz_{ch_{u, 0}} + siz_{ch_{u, 1}}$。

- $xor_u = 2(xor_{ch_{u, 0}} \oplus xor_{ch_{u, 1}}) + [siz_{ch_{u, 1}} \& 1]$。

那么插入与删除就很简单了，修改叶子节点，然后一路合并上传上来；查询即 $xor_{rt}$。

考虑怎么做全局 $+1$ 操作，$+1$ 其本质上是对于一个二进制数，找到从低到高的第一个 $0$ 赋值为 $1$，前面的全部清空为 $0$。

那么在 01trie 中，模拟进位：

- 若有进位下传到了 $u$ 节点（初始下传到 $rt$ 节点），那么若下一位为 $0$，直接赋值为 $1$ 后停止下传；否则下一位为 $1$，先赋值为 $0$ 然后继续下传。

其本质上是将所有前缀状态为 $u$ 的点的二进制下一位的 $0$ 与 $1$ 交换，故直接 `swap(ch[u][0], ch[u][1])` 即可；然后下传到**交换后**的 `ch[u][0]` 继续更新。

单次时间复杂度为 $O(dep)$，这里 $dep = \log W$。

故总时间复杂度为 $O(N \log W)$。

[**link**](https://www.luogu.com.cn/record/212721432)

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10;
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
namespace XorTree{
	const int M = 20 * N + 10;
	int cnt;
	int ch[M][2];
	int siz[M], sum[M]; 
	inline int newnode(){
		++cnt;
		siz[cnt] = sum[cnt] = 0;
		ch[cnt][0] = ch[cnt][1] = 0;
		return cnt;
	}
	inline void pushup(int k){
		siz[k] = siz[ch[k][0]] + siz[ch[k][1]];
		sum[k] = (siz[ch[k][1]] & 1) | ((sum[ch[k][0]] ^ sum[ch[k][1]]) << 1);
	}
	inline void insert(int k, int v, int dep){
		if(dep >= 20){
			++siz[k];
			return ;
		}
		if(!ch[k][v & 1])
		  ch[k][v & 1] = newnode();
		insert(ch[k][v & 1], v >> 1, dep + 1);
		pushup(k);
	}
	inline void del(int k, int v, int dep){
		if(dep >= 20){
			--siz[k];
			return ;
		}
		del(ch[k][v & 1], v >> 1, dep + 1);
		pushup(k);
	}
	inline void addall(int k){
		swap(ch[k][0], ch[k][1]);
		if(ch[k][0])
		  addall(ch[k][0]);
		pushup(k);
	}
	inline int askxor(int k){
		return sum[k];
	}
};
int n, m, op, x, v;
int rt[N], a[N], tag[N], fa[N];
vector<int> E[N];
inline void link(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs(int u, int f){
	for(auto v : E[u]){
		if(v == f)
		  continue;
		fa[v] = u;
		dfs(v, u);
		XorTree::insert(rt[u], a[v], 0);
	}
}
bool End;
int main(){
	n = read(), m = read();
	for(int u, v, i = 1; i < n; ++i){
		u = read(), v = read();
		link(u, v);
	}
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		rt[i] = XorTree::newnode();
	}
	dfs(1, 0);
	while(m--){
		op = read(), x = read();
		if(op == 1){
			++tag[x];
			XorTree::addall(rt[x]);
			if(fa[fa[x]]){
				XorTree::del(rt[fa[fa[x]]], a[fa[x]] + tag[fa[fa[x]]], 0);
				++a[fa[x]];
				XorTree::insert(rt[fa[fa[x]]], a[fa[x]] + tag[fa[fa[x]]], 0);
			}
			else if(fa[x])
			  ++a[fa[x]];
		}
		else if(op == 2){
			v = read();
			if(fa[x])
			  XorTree::del(rt[fa[x]], a[x] + tag[fa[x]], 0);
			a[x] -= v;
			if(fa[x])
			  XorTree::insert(rt[fa[x]], a[x] + tag[fa[x]], 0);
		}
		else{
			write(XorTree::askxor(rt[x]) ^ (a[fa[x]] + tag[fa[fa[x]]]));
			putchar('\n');
		}
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
