## P15732 [JAG 2024 Summer Camp #2] Do Make Segment Tree

[题目传送门](https://www.luogu.com.cn/problem/P15732)

一个不用脑子且好写的做法。（虽然直接 slope trick 好像也是不用脑子且好写）

显然相当于让你给每个叶子设个权值，然后记 $sum$ 为子树和，代价是 $\sum |sum_u-a_u|$。由于子树是区间，可以记录前缀和，然后直接机械对偶一下，相当于对于每个子树 $(u,l,r)$，连边 $(l - 1, r, 1, a_u)$ 和 $(r, l - 1, 1, -a_u)$，跑最小费用循环流。

让所有 $r $ 连向 $l - 1$ 的边先流满，注意到此时相当于只有 $(l - 1, r, 2, a_u)$ 的边，要从最左边流向最右边共 $n$ 的流量。不难发现满二叉树建出来的这张网络有很好的性质，线段树上维护当前区间左边向右边流 $k$ 的流量的最小费用即可。

核心代码：

```cpp
const ll N = (1 << 18) + 5, inf = 1e18;
int n, nn, q, a[N]; ll sum, t[N][20]; 
#define ls (p << 1)
#define rs (p << 1 | 1)
void up(int p, int val) {
    if(p > nn / 2) {t[p][0] = 0, t[p][1] = val, t[p][2] = val * 2; return;}
    rep(i, 0, n) t[p][i] = min(t[ls][i] + t[rs][i], inf); 
    per(i, n, 1) rep(j, 1, min(i, 2)) t[p][i] = min(t[p][i], t[p][i - j] + val * j);
}
void bld(int p) {if(p <= nn / 2) bld(ls), bld(rs); up(p, a[p]);}
void upd(int p) {while(p) up(p, a[p]), p >>= 1;}
void MAIN() {
    cin >> n; nn = (1 << n) - 1; CLEAR(t, 0x3f);
    rep(i, 1, nn) cin >> a[i], sum += a[i]; bld(1);
    cin >> q; while(q--) {
        int x, y; cin >> x >> y; sum = sum - a[x] + y, a[x] = y, upd(x);
        cout << sum - t[1][n] << '\n';
    }
}
```
