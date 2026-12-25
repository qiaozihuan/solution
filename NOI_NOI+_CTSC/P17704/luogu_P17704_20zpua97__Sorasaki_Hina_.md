- upd on 26.10.16：调整了数组大小。

- upd on 26.10.16：添加了代码对垃圾节点的回收，并标明了空间复杂度，顺便优化了常数。

::::warning[警示后人]
写树套树一定要回收垃圾节点啊（猫猫流泪）。
::::


时隔一万年后再次写树套树。

## sol

最长公共前缀长度至少为 $k$，哦这直接上 Trie 树，哦又看到了 $\sum|s_i|$ 不超过 $2\times 10^5$ 那这上 Trie 显然了。

首先我们把 $s_i$ 都打到 Trie 上去，然后我们能得到每个串 $s_i$ 在 Trie 上的结尾位置 $pos_i$。

继续观摩操作：

1. $opt=1$ 交换 $x,y$ 两个串，哦这直接把 $pos_x,pos_y$ 换一下就行了。
2. $opt=2$ 给了个串 $t$，区间两端点 $l,r$。

   这个 $l,r$ 先不管，我们观摩 $s_i$ 和 $t$ 的最长公共前缀长度至少为 $k$ 怎么刻画到 Trie 上。

   我们把 $t$ 放到 Trie 上走，走 $k$ 个位置后停在位置 $p$，然后所有 $pos$ 在这以 $p$ 为根的子树里的串都是合法的；
   然后我们又加了限制 $[l,r]$，立马想到转二维数点，上树套树就做完了。

于是我们梳理一下思路：

1. 把 $s_i$ 打到 Trie 上去。
2. dfs 走一遍 Trie，把每个点 $u$ 的入戳 $dfn_u$ 和出戳 $lst_u$ 求出来（因为后面要子树转区间）。
3. 树套树外层维护 $1\sim n$ 的串下标，内层维护 Trie 的 dfn 序 $1\sim idx$，把每个串的贡献 $(i,dfn[pos[i]],1)$ 打到树套树上。
4. 处理每个询问。

   - 对于询问 $(1,x,y)$，删掉串 $x,y$ 在树套树的原贡献，交换 $x,y$ 的 $pos$，然后将新贡献达到树套树里。
   - 对于询问 $(2,t,l,r)$，额可以先把 $t$ 中 $k$ 后面的字符都删了（没用），然后放到 Trie 跑。

     - 如果跑着跑着没得走了说明没有合法的串，输出 $0$；

     - 否则可以得到 Trie 的一个节点 $p$，在树套树外层 $[l,r]$、内层 $[dfn_p,lst_p]$ 中查贡献即可。



令 $S=\sum|s_i|$，时间 $O((n+m)\log n\log S)$。

---

然后被卡空间了（猫猫哭哭）。

MLE code（[hack record](https://www.luogu.com.cn/record/303350164)）

```cpp
const int N = 2e5 + 2 ;
string s,t ;
int n,m ;
int pos[N],dfn[N],tot,lst[N] ;
namespace Trie {
	int idx = 1,t[N][26] ;
	inline void insert (fs s,fi x) {
		re int p = 1 ;
		for (re fc c : s) {
			re int i = c - 'a' ;
			if (!t[p][i]) t[p][i] = ++idx ;
			p = t[p][i] ;
		}
		pos[x] = p ;
	}
	inline int query (fs s) {
		re int p = 1 ;
		for (re fc c : s) {
			re int i = c - 'a' ;
			if (!t[p][i]) return -1 ;
			p = t[p][i] ;
		}
		return p ;
	}
} ;
namespace ST {
	#define lb(x) ((x) & -(x))
	int idx ;
	struct st {int l,r,num ;} t[N * 200] ;
	struct ST {
		#define ls(x) t[(x)].l
		#define rs(x) t[(x)].r
		#define mid ((l + r) >> 1)
		int rt ;
		inline void update (int &u,fi l,fi r,fi x,fi k) {
			if (!u) u = ++idx ;
			t[u].num += k ;
			if (l == r) return ;
			x <= mid ? update(ls(u),l,mid,x,k) : update(rs(u),mid + 1,r,x,k) ;
		}
		inline ll query (fi u,fi l,fi r,fi L,fi R) {
			if (L > R || l > r || l > R || L > r || !u) return 0 ;
			if (L <= l && r <= R) return t[u].num ;
			re ll res = 0 ;
			if (L <= mid) res += query(ls(u),l,mid,L,R) ;
			if (R > mid) res += query(rs(u),mid + 1,r,L,R) ;
			return res ;
		}
	} ;
	ST bit[N] ;
	inline void update (int x,fi k,fi p) {
		while (x <= n) {
			if (!x) return ;
			bit[x].update(bit[x].rt,1,Trie::idx,k,p),x += lb(x) ;
		}
	}
	inline ll query (int l,int r,fi L,fi R) {
		re ll res = 0 ;--l ;
		while (l) res -= bit[l].query(bit[l].rt,1,Trie::idx,L,R),l -= lb(l) ;
		while (r) res += bit[r].query(bit[r].rt,1,Trie::idx,L,R),r -= lb(r) ;
		return res ;
	}
}
inline void dfs (fi u) {
	dfn[u] = ++tot ;
	for (re int i = 0 ; i < 26 ; ++i) if (Trie::t[u][i]) dfs(Trie::t[u][i]) ;
	lst[u] = tot ;
}
inline void solve () {
	read(n,m) ;
	for (re int i = 1 ; i <= n ; ++i) cin >> s,Trie::insert(s,i) ;
	dfs(1) ;
	for (re int i = 1 ; i <= n ; ++i) ST::update(i,dfn[pos[i]],1) ;
	while (m--) {
		re int op,x,y,l,r,k ;
		read(op) ;
		if (op == 1) {
			read(x,y) ;
			if (x == y) continue ;
			ST::update(x,dfn[pos[x]],-1),ST::update(y,dfn[pos[y]],-1) ;
			swap(pos[x],pos[y]) ;
			ST::update(x,dfn[pos[x]],1),ST::update(y,dfn[pos[y]],1) ;
		}
		if (op == 2) {
			cin >> t ;
			read(k,l,r),t.erase(k,t.size() - k) ;
			re int u = Trie::query(t) ;
			if (u == -1) write(0,endl) ;
			else write(ST::query(l,r,dfn[u],lst[u]),endl) ;
		}
	}
}
int main () {
	solve() ;
	return 0 ;
}
```

~请记住这个代码现在的样子~

观察到 `op` $=1$ 时我们进行了四次 `update` 操作，这是非常浪费节点的。

树状数组上走的步数 $stp\approx18$、树套树内部的层数 $dep\approx18$，$m$ 次操作可以顶到 $2\times 10^5\times4\times18^2\approx2.59\times10^{8}$ 个节点，这直接炸完了。

观察树套树内部，如果有一个 $u$ 的 $num$ 变为 $0$ 了，那么子树已经彻底清空了，我们直接把这个节点给回收掉，放到一个空闲链表里。

更具体地，我们连链表都不用开，直接维护一个链头 $head$，然后拿 $t[u].l$ 当 $next$ 指针使就行了。

新开节点的时候从链头拿节点（链表没有空闲节点再考虑新开节点），回收节点的时候从链头插入节点即可。

这一个优化只在树套树内部有修改，我就直接贴树套树代码了：

```cpp
namespace ST {
#define lb(x) ((x) & -(x))
	int idx,head ;
	struct st {int l,r,num ;} t[30000000] ;
	inline int new_node () {//新建一个节点
		re int u ;
		if (head) u = head, head = t[u].l, t[u].l = t[u].r = t[u].num = 0 ;
		else u = ++idx ;
		return u ;
	}
	inline void free_node (fi u) {//回收节点
		t[u].l = head, head = u ;
	}
	struct ST {
#define ls(x) t[(x)].l
#define rs(x) t[(x)].r
#define mid ((l + r) >> 1)
		int rt ;
		inline void update (int &u,fi l,fi r,fi x,fi k) {
			if (!u) u = new_node() ;
			t[u].num += k ;
			if (l == r) {
				if (!t[u].num) free_node(u), u = 0 ;
				return ;
			}
			x <= mid ? update(ls(u),l,mid,x,k) : update(rs(u),mid + 1,r,x,k) ;
			if (!t[u].num) free_node(u), u = 0 ;
		}
		inline ll query (fi u,fi l,fi r,fi L,fi R) {
			if (L > R || l > r || l > R || L > r || !u) return 0 ;
			if (L <= l && r <= R) return t[u].num ;
			re ll res = 0 ;
			if (L <= mid) res += query(ls(u),l,mid,L,R) ;
			if (R > mid) res += query(rs(u),mid + 1,r,L,R) ;
			return res ;
		}
	} ;
	ST bit[N] ;
	inline void update (int x,fi k,fi p) {
		while (x <= n) {
			bit[x].update(bit[x].rt,1,tot,k,p),x += lb(x) ;
		}
	}
	inline ll query (int l,int r,fi L,fi R) {
		re ll res = 0 ;--l ;
		while (l) res -= bit[l].query(bit[l].rt,1,tot,L,R),l -= lb(l) ;
		while (r) res += bit[r].query(bit[r].rt,1,tot,L,R),r -= lb(r) ;
		return res ;
	}
}
```

这样写会优化很多空间，开的节点峰值不会超过 $2\times10^7$ 个。

**然后美美 [T](https://www.luogu.com.cn/record/303340867) 掉。**（猫猫急哭）

最大点 $3.57s$。~我没招了~

没办法只能爆改树套树，`update` 和 `query` 改成非递归（`query` 要改成非递归只能改成内部前缀查询了）

最终代码：

非递归树套树就当观赏看吧。（猫猫叹气）

[record](https://www.luogu.com.cn/record/303355345)

```cpp
const int N = 2e5 + 5 ;
string s,t ;
int n,m,tot ;
int pos[N],dfn[N],lst[N] ;
namespace Trie {
	int idx = 1,t[N][26] ;
	inline void insert (fs s,fi x) {
		re int p = 1 ;
		for (re fc c : s) {
			re int i = c - 'a' ;
			if (!t[p][i]) t[p][i] = ++idx ;
			p = t[p][i] ;
		}
		pos[x] = p ;
	}
	inline int query (fs s) {
		re int p = 1 ;
		for (re fc c : s) {
			re int i = c - 'a' ;
			if (!t[p][i]) return -1 ;
			p = t[p][i] ;
		}
		return p ;
	}
} ;
namespace ST {
#define lb(x) ((x) & -(x))
#define ls(x) t[(x)].l
#define rs(x) t[(x)].r
	int idx,head ;
	struct st {int l,r,v ;} t[25000005] ;
	inline int newnode () {
		if (head) {
			re int u = head ;
			head = t[u].l,t[u].l = t[u].r = t[u].v = 0 ;
			return u ;
		}
		return ++idx ;
	}
	inline void delnode (int u,fi x,int l,int r) {
		while (u && l <= r) {
			re int mid = (l + r) >> 1,nxt = (x <= mid ? ls(u) : rs(u)) ;
			ls(u) = head,head = u ;
			if (l == r) break ;
			x <= mid ? r = mid : l = mid + 1 ;
			u = nxt ;
		}
	}
	struct ST {
		int rt ;
		inline void insert (fi x) {
			if (!rt) rt = newnode() ;
			re int u = rt,l = 1,r = tot ;
			while (1) {
				++t[u].v ;
				if (l == r) break ;
				re int mid = (l + r) >> 1 ;
				if (x <= mid) {
					if (!ls(u)) ls(u) = newnode() ;
					u = ls(u),r = mid ;
				}
				else {
					if (!rs(u)) rs(u) = newnode() ;
					u = rs(u),l = mid + 1 ;
				}
			}
		}
		inline void erase (fi x) {
			if (!rt) return ;
			if (t[rt].v == 1) {delnode(rt,x,1,tot),rt = 0 ;return ;}
			--t[rt].v ;
			re int u = rt,l = 1,r = tot ;
			while (l < r) {
				re int mid = (l + r) >> 1 ;
				if (x <= mid) {
					if (t[ls(u)].v == 1) {delnode(ls(u),x,l,mid),ls(u) = 0 ;break ;}
					u = ls(u),--t[u].v,r = mid ;
				}
				else {
					if (t[rs(u)].v == 1) {delnode(rs(u),x,mid + 1,r),rs(u) = 0 ;break ;}
					u = rs(u),--t[u].v,l = mid + 1 ;
				}
			}
		}
		inline int query (fi x) {
			if (!rt || x <= 0) return 0 ;
			if (x >= tot) return t[rt].v ;
			re int res = 0,u = rt,l = 1,r = tot ;
			while (u && l <= r) {
				if (x >= r) {res += t[u].v ;break ;}
				re int mid = (l + r) >> 1 ;
				if (x <= mid) u = ls(u),r = mid ;
				else res += t[ls(u)].v,u = rs(u),l = mid + 1 ;
			}
			return res ;
		}
	}bit[N] ;
	inline void replace (int x,fi oldv,fi newv) {
		for (; x <= n ; x += lb(x)) bit[x].erase(oldv),bit[x].insert(newv) ;
	}
	inline void insert (int x,fi v) {
		for (; x <= n ; x += lb(x)) bit[x].insert(v) ;
	}
	inline int query (int l,int r,fi L,fi R) {
		if (L > R) return 0 ;
		re int res = 0 ;--l ;
		while (r) {if (bit[r].rt) res += bit[r].query(R) - bit[r].query(L - 1) ;r -= lb(r) ;}
		while (l) {if (bit[l].rt) res -= bit[l].query(R) - bit[l].query(L - 1) ;l -= lb(l) ;}
		return res ;
	}
}
inline void dfs (fi u) {
	dfn[u] = ++tot ;
	for (re int i = 0 ; i < 26 ; ++i) if (Trie::t[u][i]) dfs(Trie::t[u][i]) ;
	lst[u] = tot ;
}
inline void solve () {
	read(n,m) ;
	for (re int i = 1 ; i <= n ; ++i) cin >> s,Trie::insert(s,i) ;
	dfs(1) ;
	for (re int i = 1 ; i <= n ; ++i) ST::insert(i,dfn[pos[i]]) ;
	while (m--) {
		re int op,x,y,l,r,k ;
		read(op) ;
		if (op == 1) {
			read(x,y) ;
			if (x == y) continue ;
			ST::replace(x,dfn[pos[x]],dfn[pos[y]]) ;
			ST::replace(y,dfn[pos[y]],dfn[pos[x]]) ;
			swap(pos[x],pos[y]) ;
		}
		if (op == 2) {
			cin >> t,read(k,l,r),t.erase(k,t.size() - k) ;
			re int u = Trie::query(t) ;
			write(u == -1 ? 0 : ST::query(l,r,dfn[u],lst[u]),endl) ;
		}
	}
}
int main () {
	solve() ;
	return 0 ;
}
```
