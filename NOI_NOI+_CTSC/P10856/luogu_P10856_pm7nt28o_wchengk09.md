> 为什么我做 DS 题的思路总是和别人不一样……
>
> 为什么我卡常卡了一晚上……

以下设 $v_p$ 表示 $v$ 二进制下从低往高第 $p$ 位（$p$ 从 $0$ 开始）。

首先我们发现操作 $1$ 可以合并，因此原问题相当于：$q$ 组询问，每次给定 $l,r,x$，求 $a_i\gets a_{i\oplus x}$ 后，$[l,r]$ 内的颜色段数。

根据套路，区间 $[l,r]$ 内的颜色段数 $=1+\sum\limits_{i=l+1}^r[a_i\neq a_{i-1}]$。因此我们可以拆贡献，对于每一个 $i,j$ 满足 $a_i\neq a_j$，统计出有哪些 $x$ 满足 $(i\oplus x)+1=j\oplus x$。

考虑方程 $(i\oplus x)+1=j\oplus x$。通过手玩一些情况，我们发现这个方程有解当且仅当存在一个 $p$，使得 $\forall q\in [0,p],i_q\neq j_q$ 且 $\forall q\in [p+1,k-1],i_q=j_q$。换句话说，$i$ 和 $j$ 的高位相同，低位不同。

并且我们发现异或完 $x$ 以后，$i$ 的 $0\sim p$ 位会变成 $011111\dots$ 这样的形式，$j$ 的 $0\sim p$ 位会变成 $100000\dots$ 这样的形式。因此 $x$ 的 $0\sim p$ 位被完全确定了，我们设其为 $x'$。$x$ 的 $p+1\sim k-1$ 位可以任意填。

考虑枚举 $(j,p)$，我们发现 $i$ 和 $x'$ 被唯一确定了，而 $(j,p)$ 总共只有 $2^kk$ 对，因此合法的 $(i,j,p,x')$ 四元组总共也只有 $2^kk$ 个，可以全部求出来。我们对于每个 $(p,x')$ 维护一个集合 $S_{p,x'}$，每次遇到一个合法的四元组 $(i,j,p,x')$，就把 $j$ 加入 $S_{p,x'}$。

对于一组询问 $(l,r,x)$，考虑枚举 $p$，由于 $x'$ 是 $x$ 的 $0\sim p$ 位，$x'$ 也被唯一确定了。对于一个 $(i,j,p,x')$，如果 $j\oplus x\in [l+1,r]$ 就会对答案产生 $1$ 的贡献。于是我们相当于要求出 $\sum\limits_{j\in S_{p,x'}}[j\oplus x\in [l+1,r]]$。

这是一个经典问题，先通过差分转化成 $\sum\limits_{j\in S_{p,x'}}[j\oplus x\leq r]$，然后对每个 $S_{p,x'}$ 开一棵 0-1 Trie 维护即可。

时间复杂度 $O((2^k+m)k^2)$，其中插入 0-1 trie 的时间复杂度为 $O(2^kk^2)$，单次询问复杂度为 $O(k^2)$。

直接写这个做法可能会获得 TLE + MLE，这里提供一些卡常技巧：

- 不要对于每一个 $S_{p,x'}$ 都单独开一个 trie 数组，只需要在全局开一个大的 trie 数组，然后所有 trie 树共享编号池即可；
- 注意到 $S_{p,x'}$ 内所有 $j$ 的低 $p$ 位均相同，因此只需要记录 $p+1\sim k-1$ 这些位即可，可以减小 01 trie 的深度；
- 注意到 $(p,x')$ 只有 $0\leq x'\lt 2^{p+1}$ 时有意义，因此我们可以对每一个 $p$ 用 `new[]` 动态申请 $2^{p+1}$ 的内存，空间复杂度由 $O(2^kk)$ 降低为 $O(\sum\limits_{p=0}^{k-1}2^{p+1})=O(2^{k+1})$。
- 由于我们是按照从小到大的顺序插入 $j$，可以参考线性建虚树的方法，求出 $j$ 和上一次插入元素的 LCP，然后从 LCP 那个结点开始往下跳，不需要每次从根开始跳，可以节省一定时间。
- 尽量不要使用 `vector`。
- 尽量将递归改成非递归。
- 减少 `if` 分支数量，便于 CPU 进行分支预测。
- **使用快读**。

加入以上所有优化后的代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXK = 18;
const int MAXNODES = 10000005;
int T,n,k,m;
int a[1 << MAXK];

inline char gc () {
    static char buf[1048576], *p1 = buf, *p2 = buf;
    return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1048576, stdin), p1 == p2) ? EOF : *p1 ++ ;
}

int read () {
    int ans = 0; char ch = gc();
    while(!isdigit(ch)) ch = gc();
    while(isdigit(ch)) ans = ans * 10 + ch - '0', ch = gc();
    return ans;
}

struct TrieNode {
    int ch[2];
    int sz;
	int fa;
} tr[MAXNODES];
int ncnt = 0;

struct Trie{
    int digs;
    int root,cur;
	int lst;
    Trie(){root = ++ncnt,cur = root,lst = -1;}
    void insert(int x){
		int lcp = (lst == -1 ? digs - 1 : 31 ^ __builtin_clz(x ^ lst));
		if (lst != -1)for (int i = lcp;i >= 0;i --)cur = tr[cur].fa;
        for (int i = lcp;i >= 0;i --){
            int b = x >> i & 1;
            int &nxt = tr[cur].ch[b];
            if (!nxt){
				nxt = ++ncnt;
				tr[nxt].fa = cur;
			}
            cur = nxt;
        }
        tr[cur].sz ++;
		// assert(x > lst);
		lst = x;
    }

	int query(int c, int r) {
		int p = root;
		int ans = 0;
		for (int dep = digs - 1; dep >= 0 && p; --dep) {
			int cb = (c >> dep) & 1;
			int child = tr[p].ch[cb];
			if ((r >> dep) & 1) {
				if (child) ans += tr[child].sz;
				p = tr[p].ch[cb ^ 1];
			} else {
				p = child;
			}
		}
		return ans + (p ? tr[p].sz : 0);
	}

};
Trie *ys[MAXK + 1];

int main(){
    T = read(),k = read(),m = read();
    for (int i = 1;i <= k;i ++){
		ys[i] = new Trie[1 << i];
        for (int x = 0;x < (1 << i);x ++){
            ys[i][x].digs = k - i;
        }
    }
    n = 1 << k;
    for (int i = 0;i < n;i ++)a[i] = read();
    for (int y = 0;y < n;y ++){
        for (int i = 1;i <= k;i ++){
            int mask = (1 << i) - 1;
            int x = y ^ mask;
            int d = (x & mask) ^ mask ^ (1 << (i - 1));
            if (a[x] != a[y]){
                ys[i][d].insert(y >> i);
            }
        }
    }
    for (int i = ncnt;i >= 1;i --)
		if (tr[i].fa)tr[tr[i].fa].sz += tr[i].sz;
    int delta = 0,lastans = 0;
    while (m --){
        int op = read();
        if (op == 1){
            int x = read();
            x ^= T * lastans;
            delta ^= x;
        }
        if (op == 2){
            int l = read(),r = read();
            l ^= T * lastans;
            r ^= T * lastans;
            if (l > r)swap(l,r);
            int cnt = 1;
            for (int i = 1;i <= k;i ++){
                int low = delta & ((1 << i) - 1);
                int lb = 1 << (i - 1);
                int ll = l - lb,rr = r - lb;
                if (rr >= 0)cnt += ys[i][low].query(delta >> i,rr >> i);
                if (ll >= 0)cnt -= ys[i][low].query(delta >> i,ll >> i);
            }
            printf("%d\n",lastans = cnt);
        }
    }
    return 0;
}
```
