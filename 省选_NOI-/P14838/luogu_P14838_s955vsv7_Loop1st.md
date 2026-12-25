设 $m=2^fg$。其中 $g$ 为奇数。不妨令 $a_1 = m$。设 $v_2(a_i)=r_i$，若 $r_i\ne r_{i+1}$，则 $a_i+a_{i+1}$ 显然为奇数，所以 $r_1=r_2=\dots=f$。设 $a_i+a_{i+1}=2^{f+c_i}$，则要求 $nf+\sum c_i$ 为奇数。

显然 $2^{c_i}$ 部分由两个奇数 $x, y$ 的和得到，不妨设 $x<y$，则 $y<2^c<2y$，$x+y=2^{\lceil\log y\rceil}$。

如果我们将满足条件的 $x, y$ 连边 $x\leftrightarrow y$，边权为 $\lceil\log y\rceil\bmod2$，则容易发现是一个树的结构，加上 $1$ 和 $1$ 有一个自环。那么构造 $a$ 其实就是在这个图上找一个长度为 $n$ 的回路，包含 $g$，且边权和为奇数。由于回路一定经过偶数次树边，所以树边没有贡献，且经过 $1$ 和 $1$ 的自环当且仅当 $n$ 为奇数。而 $1+1=2$，所以 $\sum c_i\equiv n\pmod2$。所以要求 $n(f+1)$ 为奇数，这要求 $n$ 和 $f+1$ 都是奇数。

还要考虑是否可以构造一个包含 $g$ 的回路，且经过自环。那么最短的路径是先从 $g$ 走到 $1$，然后走一个自环，再回到 $g$，长度为 $2\text{deg}(g)+1$。所以还要求 $n \ge 2\text{deg}(g)+1$。更长的路径都可以通过走一步再回来得到，所以满足上述条件的 $n$ 都有解。

时间复杂度 $\mathcal{O}(T\log V)$，因为 $y$ 变为 $2^{\lceil\log y\rceil}-y$ 则二进制下最高位会变为 $0$，至多在树上走 $\mathcal O(\log V)$ 步。
```cpp
namespace Loop1st {

void Main(int tc) {
    ll n, m; cin >> n >> m;
    ll f = __lg(m & -m), g = m >> f;
    if (!(n & 1) || (f & 1)) { cout << "NO\n"; return ; }
    int dep = 0;
    while (g != 1) {
        dep++;
        g = (1ll << (__lg(g) + 1)) - g;
    }
    cout << ((dep << 1 | 1) <= n ? "YES\n" : "NO\n");
}

}
```
