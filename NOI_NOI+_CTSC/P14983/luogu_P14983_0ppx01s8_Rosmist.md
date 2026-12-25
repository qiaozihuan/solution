题目 Hoof, Paper, Scissors Triples 来源 USACO 2026 First Contest, Platinum。

在“蹄子剪刀布”游戏中，蹄子胜剪刀，剪刀胜布，布胜蹄子。现在有 $N$ 头奶牛玩“蹄子剪刀布”，第 $i$ 头奶牛出蹄子、布、剪刀的概率分别为 $\frac{h_i}{h_i+p_i+s_i},\frac{p_i}{h_i+p_i+s_i},\frac{s_i}{h_i+p_i+s_i}$。求奶牛三元组 $(A,B,C)$ 的数量，满足 $A$ 对 $B$ 时 $A$ 的胜率高于 $B$，$B$ 对 $C$ 时 $B$ 的胜率高于 $C$，$C$ 对 $A$ 时 $C$ 的胜率高于 $A$，通过循环移位得到的三元组视为同一种。

首先，合法的三元组 $(i,j,k)$ 中 $i,j,k$ 互不相同，且 $(i,j,k)$ 和 $(i,k,j)$ 不可能同时合法。

计算可得，奶牛 $i$ 对奶牛 $j$ 时的胜率为

$$\frac{h_i s_j+p_i h_j+s_i p_j}{(h_i+p_i+s_i)(h_j+p_j+s_j)}.$$

那么，奶牛 $i$ 的胜率高于奶牛 $j$ 的条件化简可得

$$h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-h_j)>0.$$

发现不等式左侧各项系数和结构比较对称。考虑引入三次单位根 $\omega=\frac{-1+\sqrt{3}i}{2}$，记复数

$$z_i=h_i+p_i\omega+s_i\omega^2=\frac{2h_i-p_i-s_i}{2}+\frac{\sqrt{3}(p_i-s_i)}{2}i.$$

条件可以转化为

$$\operatorname{Im}(z_i\overline{z_j})=\frac{\sqrt{3}}{2}[h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-h_j)]>0.$$

或者忽略不影响符号的常系数记平面向量 $v_i=(2h_i-p_i-s_i,p_i-s_i)$，那么条件等价于 $v_j\times v_i>0$。几何上，条件表明在复平面上 $z_i$ 位于 $z_j$ 逆时针方向且旋转角在 $(0,\pi)$ 内的位置，即 $\arg(z_i)-\arg(z_j)\in(0,\pi)\pmod{2\pi}$。

因此原问题等价于**求三元组 $\{i,j,k\}$ 的数量，满足 $z_i,z_j,z_k$ 辐角互不相同，且在复平面上从 $z_j$ 到 $z_i$、从 $z_k$ 到 $z_j$、从 $z_i$ 到 $z_k$ 逆时针旋转的旋转角都小于 $\pi$**。

考虑反过来统计不合法的三元组。可以证明，$\{i,j,k\}$ **不合法**，当且仅当**存在某个 $\theta$，使得 $z_i,z_j,z_k$ 的辐角都在 $[\theta,\theta+\pi]\pmod{2\pi}$ 内**（这样必然存在一个旋转角不小于 $\pi$），也就是**三者位于同一个边界过原点的闭半平面内**。

因此，考虑将 $z_i$ 按辐角排序（可以先判断象限，再根据叉积或斜率排序），对于每个 $z_i$，通过双指针找到满足 $\arg(z_j)\in[\arg(z_i),\arg(z_i)+\pi]\pmod{2\pi}$（即 $v_i\times v_j\ge 0$）的 $z_j$ 共 $x$ 个（含 $z_i$），也就可以得到 $\frac{(x-1)(x-2)}{2}$ 种不合法方案。

然而，当辐角正好相差 $\pi$，比如 $\arg(z_i)+\pi\equiv\arg(z_j)\equiv\arg(z_k)\pmod{2\pi}$ 时，方案可能重复计算，需要精细实现或者将多算的部分减回去。

注意到当 $h_i=p_i=s_i$ 时，$z_i=0$，和任何 $z_j,z_k$ 组合都不合法，可以在最开始就直接忽略或者单独处理。

最后，答案就是总数 $\frac{N(N-1)(N-2)}{6}$ 减去不合法方案的数量。时间复杂度 $O(\sum N\log N)$，瓶颈是排序。

当然，其实 $h_i(s_j-p_j)+p_i(h_j-s_j)+s_i(p_j-h_j)=(h_i-s_i)(s_j-p_j)-(s_i-p_i)(h_j-s_j)$ 也许可以直接观察出向量 $(h_i-s_i,s_i-p_i)$ 之间叉积的形式，但是如果我能直接观察出来就不会写前面那堆东西了。

:::info[代码]

```cpp
#include <bits/stdc++.h>
int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    int t;
    std::cin >> t;
    while (t--) {
        int n;
        std::cin >> n;
        std::vector<std::pair<long long, long long>> b;
        for (int i = 0; i < n; i++) {
            int x, y, z;
            std::cin >> x >> y >> z;
            if (x * 2 - y - z != 0 || y - z != 0) {
                int u = x * 2 - y - z;
                int v = y - z;
                int w = std::abs(std::__gcd(u, v));
                b.emplace_back(u / w, v / w);
            }
        }
        n = b.size();
        std::sort(b.begin(), b.end(), [](const std::pair<long long, long long> &x, const std::pair<long long, long long> &y) -> bool {
            int fx = x.second == 0 ? (x.first > 0 ? 0 : 1) : (x.second > 0 ? 0 : 1);
            int fy = y.second == 0 ? (y.first > 0 ? 0 : 1) : (y.second > 0 ? 0 : 1);
            if (fx != fy)
                return fx < fy;
            return x.second * y.first < y.second * x.first;
        });
        long long res = (long long)n * (n - 1) * (n - 2) / 6;
        for (int i = 0, j = 0; i < n; i++) {
            while (j < n + i && (j < n || b[j % n] != b[i]) && b[j % n].second * b[i].first - b[j % n].first * b[i].second >= 0)
                j++;
            res -= (long long)(j - i - 1) * (j - i - 2) / 2;
        }
        for (int i = 0, j = 0, k = 0; i < n; i = j) {
            while (j < n && b[i] == b[j])
                j++;
            k = std::max(k, j);
            while (k < n && b[k].second * b[i].first - b[k].first * b[i].second > 0)
                k++;
            if (k < n && b[k].second * b[i].first - b[k].first * b[i].second == 0) {
                int l = k;
                while (l < n && b[k] == b[l])
                    l++;
                res += (long long)(j - i) * (l - k) * (j - i + l - k - 2) / 2;
            }
        }
        std::cout << res << '\n';
    }
    return 0;
}
```

:::
