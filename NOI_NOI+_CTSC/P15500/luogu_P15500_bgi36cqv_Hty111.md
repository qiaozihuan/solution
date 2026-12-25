发现怎么随机到的题没有人发题解。

> 题意简述：求一个 $n \times n$ 的网格上，$4$ 个顶点都在网格线上，且面积为 $S$ 的正方形有多少个，如果有无穷个，输出 `-1`。数据范围：$n \le 2000$，$0.01 \le S \le 2n^2$，$S$ 小数点后最多有 $2$ 位小数。

我们考虑像弦图一样，将这个正方形嵌进一个边与坐标轴平行的外接正方形中。设外接正方形的边长为 $k$，原正方形的四个顶点将外接正方形的每条边分成 $u, v$ 两部分（不妨设 $u > 0, v \ge 0$）。此时，原正方形的四个顶点可以分解到两个正交的框上（外接红框与内接绿框）。

![](https://cdn.luogu.com.cn/upload/image_hosting/qk9ctbfe.webp)

我们先看无穷个的判定。不难发现，有无穷个这样的正方形，**当且仅当**所有的顶点在某一维度上的坐标都是整数，且正方形未卡满网格边界，这样我们就可以在另一个维度上连续平移。可以证明，这是存在无穷多个正方形的充要条件。

这等价于判断是否存在非负整数 $u, v \in \mathbb{N}$，满足 $u^2 + v^2 = S$ 且 $u + v < n$。只要满足这一条件，我们就可以选定一维卡在整点网格线上作为基准，然后在另一维上自由平移。这一部分我们可以用 $\mathcal{O}(n^2)$ 的时间预处理出所有满足要求的整数 $S$。

下面来看有穷的情况。排除四个顶点在同一维度上均为整数的情况后，四个顶点落在横线或竖线上的状态，要么是“三个点同维、另一个点异维”，要么是“两两分别在两个维度上”。

不难发现，“三个点同维”以及“相邻两点同维”的情况，由坐标作差必然能推出 $u, v \in \mathbb{N}$，这直接退化到了上述无穷解（当 $u + v < n$ 时）或外接框卡满边界（当 $u + v = n$ 时）的情况。

因此，只有**对角顶点同维**的两种情况会产生新的有限解，此时必有 $u \pm v \in \mathbb{N}$，我们需要分类讨论：

- **第一类：$u + v = k \in \mathbb{Z}^+$**。
  这时就是如上图外侧红框的正方形位于格点处（左右顶点在竖线上，上下顶点在横线上），需要满足 $u + v = k \in \mathbb{Z}^+$，且 $u^2 + v^2 = S$。这是一组二元二次方程（将 $k$ 视作常数），于是解得：
  $$u, v = \frac{k \pm \sqrt{2S - k^2}}{2}$$
  由于 $u, v \ge 0$ 且外接框不能超出网格，必须满足 $k^2 \le 2S$，$k \ge \sqrt{2S - k^2}$ 以及 $k \le n$，解得整数 $k$ 的范围是：
  $$k \in \left[\lceil\sqrt{S}\rceil, \; \min\left(n, \lfloor\sqrt{2S}\rfloor\right)\right]$$
  然后我们枚举 $k$。对于任意合法的 $k$，外接框可以平移到的整点位置有 $(n - k + 1)^2$ 个；同时 $u, v$ 可以交换，所以贡献为 $2(n - k + 1)^2$。

  **注意**：当恰好满足 $k^2 = S$（此时 $v = 0$）或 $k^2 = 2S$（此时 $u = v = \frac{\sqrt{2S}}{2}$）时，这两种情况都只能计算 $1$ 次贡献，因为交换 $u, v$ 形成的正方形和原先的摆放方式完全一致。

- **第二类：$|u - v| = d \in \mathbb{N}$**。
  这时就是上图中内侧绿色正方形位于格线处的情况（上下顶点在竖线上，左右顶点在横线上）。不妨设 $u \ge v$，此时 $u - v = d \in \mathbb{N}$，且 $u^2 + v^2 = S$，同理可解得：
  $$u, v = \frac{\sqrt{2S - d^2} \pm d}{2}$$
  此时外接框边长为 $l = u + v = \sqrt{2S - d^2} \le n$，且需满足 $v > 0$（即 $d < \sqrt{S}$），所以此时整数 $d$ 的枚举范围为：
  $$d \in \left[\left\lceil \sqrt{\max(0, 2S - n^2)} \right\rceil, \; \lceil\sqrt{S}\rceil - 1\right]$$
  对于每一个 $d$，其合法平移位置数为 $w^2 = [\max(0, n - d + 1 - 2\lceil v \rceil)]^2$（可通过设绿色正方形左下角所在的网格坐标列不等式求解，读者自证）。所以当 $d = 0$ 时贡献为 $w^2$，当 $d > 0$ 时交换 $u, v$ 的贡献为 $2w^2$。

- **容斥去重**。
  我们发现，如果第二类所枚举的 $d$ 正好满足外接框边长 $k = \sqrt{2S - d^2} \in \mathbb{Z}^+$，则说明 $u + v \in \mathbb{Z}^+$，从而 $2u, 2v \in \mathbb{N}$。这分为两种情况：
  1. $k$ 与 $d$ 同奇偶：此时 $u, v$ 都是整数，其合法位置已经在第一类中完整统计过了，因此在第二类中跳过不统计；
  2. $k$ 与 $d$ 一奇一偶：此时 $u, v$ 小数点后均为 $.5$，第一类只统计了外接正方形放在整点格线上的情况，而没有统计内接绿色正方形放在整点格线（外接框错开半格）的情况，因此仍需要加上第二类的计数。

至此，我们最终的答案就已经求出来了，实现时为了防止精度误差，我们可以将 $S \times 100$ 作为面积。

每次查询枚举的区间长度均不超过 $(\sqrt{2} - 1)\sqrt{S} \le (\sqrt{2} - 1)n$，两类合计枚举不超过 $(2\sqrt{2} - 2)n \approx 0.828n$ 次。算上一开始预处理的 $\mathcal{O}(n^2)$，总时间复杂度为 $\mathcal{O}(n^2 + qn)$，可以通过本题。

::::info[代码]
```cpp
int main(){
    ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
    int n, q; cin>>n>>q;
    for(int i = 0; i <= n; i ++){ 
        for(int j = 0; j <= n; j ++) if(i * i + j * j <= n * n && i + j < n) wqp[i * i + j * j] = 1;
    }
    while(q --){
        double s; cin>>s;
        LL s100 = llround(s * 100.);
        if(s100 % 100ll == 0){
            LL S = s100 / 100;
            if(S < 1ll * n * n && wqp[S]) { cout<<"-1\n"; continue; }
        }
        LL ans = 0;
        // u + v \in Z
        LL mn = ceil(sqrt(s) - eps);
        while(100ll * mn * mn < s100) mn ++;
        LL mx = floor(sqrt(2. * s) + eps);
        while(100ll * mx * mx > 2 * s100) mx --;
        mx = min(mx, 1ll * n);
        for(LL k = mn; k <= mx; k ++){
            LL w = (n - k + 1) * (n - k + 1);
            if(100ll * k * k == s100 || 100ll * k * k == 2 * s100) ans += w;
            else ans += 2 * w;
        }
        // |u - v| \in Z
        mn = 0;
        if(2 * s100 > 100ll * n * n) mn = ceil(sqrt(2. * s - 1. * n * n) - eps);
        mx = ceil(sqrt(s) - eps);
        while(mx >= 0 && 100ll * mx * mx >= s100) mx --;
        for(LL d = mn; d <= mx; d ++){
            double l = sqrt(2. * s - d * d), v = (l - d) / 2.;
            LL cv = ceil(v - eps), w = n - d + 1 - 2 * cv;
            if(w <= 0) continue;
            LL k = llround(l);
            if(fabs(l - k) < eps){
                if((k + d) & 1) ans += (d == 0 ? 1 : 2) * w * w;
                continue;
            }
            ans += (d == 0 ? 1 : 2) * w * w;
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
::::
