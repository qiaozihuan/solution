[P3271 [JLOI2016] 方](https://www.luogu.com.cn/problem/P3271)

---

一个 $n$ 行 $m$ 列的网格图，共有 $(n+1)(m+1)$ 个格点。给定 $k$ 个坏点的位置，求满足四个顶点都在非坏点的格点上的正方形数量。答案对 $10^8+7$ 取模。

$n,m\le 10^6,k\le 2\cdot10^3$。

---

直接枚举显然不可做，注意到 $k$ 相对较小，考虑从坏点入手，枚举顶点是坏点的正方形。注意到算重的问题，自然地考虑容斥，记 $c_i \ (0\le i\le 4)$ 为**至少**有 $i$ 个顶点是坏点的正方形数量，易得答案 $ans=c_0-c_1+c_2-c_3+c_4$。注意：以下表述中对于一个点 $P$，$P_x$ 是其所在行数，$P_y$ 是其所在列数。

定义**直正方形**为四边均分别与横轴或纵轴平行的正方形。注意到正方形可能是倾斜的，但对于给定的边长为 $i$ 的直正方形，其内接正方形（包括直正方形）的数量是唯一确定的，为 $i$，即下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/l1yecapn.png)

---

考虑 $c_0$，我们只需要枚举直正方形的**边长**即可。整个网格图中共有 $(n-i+1)(m-i+1)$ 个边长为 $i$ 的直正方形，每个直正方形内有 $i$ 个正方形，故
$$
c_0=\sum_{i=1}^{\min\{n,m\}} i(n-i+1)(m-i+1)
$$
时间复杂度 $O(n)$（以下认为 $n$ 与 $m$ 同阶）。

---

考虑 $c_1$，我们可以枚举这个坏点 $P$。记 $l=P_y,r=m-l,u=P_x,d=n-u$。为省去判断边界的步骤，问题转化**为顶点或边经过 $P$ 的直正方形个数**，因为任何以 $P$ 为顶点之一的正方形，其外接直正方形必定在网格图内且由其唯一确定。
![](https://cdn.luogu.com.cn/upload/image_hosting/mugy3nny.png)
直接枚举这样的直正方形，总时间复杂度 $O(nk)$ 显然不可行；但要快速统计同时满足 $l,r,u,d$ 对正方形的限制，需要不小的分讨。正难则反，以其中一个朝向为例，记 $q=\min\{m,u\}$，则总直正方形个数为 $\sum_{i=1}^{q} i+1=q(q+3)/2$。接着考虑什么时候直正方形是不合法的，容易发现当直正方形的边长 $i>l$ 时，有 $q-l$ 个单位长度从左边突出了网格图，这部分要减去，即 $\sum_{i=l+1}^{q} q-l+1=[l<q](q-l)(q-l+1)/2$；当 $i>r$ 时同理。故
$$
\begin{aligned}
c_1'=q(q+3)/2-[l<q](q-l)(q-l+1)/2-[r<q](q-r)(q-r+1)/2
\end{aligned}
$$
对 $4$ 个方向分别统计，再**减去重合的部分**即 $\min\{l,u\}+\min\{u,r\}+\min\{r,d\}+\min\{d,l\}$，就能得到 $c_1$ 了。

时间复杂度 $O(k)$。

---

考虑 $c_2$，我们可以枚举两个坏点 $P,Q$，为方便统计，枚举时令 $P_x<Q_x$ 或 $P_x=Q_x\land P_y<Q_y$。首先，以 $\overline{PQ}$ 为一边的正方形有两个，以 $\overline{PQ}$ 为对角线的正方形有一个，它们的坐标计算不再赘述，详见代码。

同时，注意到 $c_3$ 和 $c_4$ 的统计方法与 $c_2$ 类似，于是同 $c_2$ 一起计算，只需要判断另外两个点是否是坏点即可，此处我采用 `unordered_set` 实现（手写哈希表应该还能再快）。还有一个坑点调了我好久，为了避免 $c_3$ 算重，首先想到的是规定 $3$ 个点之间的位置关系，但这样很繁琐而且容易出问题导致我没调出来。于是干脆全部算上，在最后除以 $C_3^2=3$，$c_4$ 类似地除以 $C_4^2=6$ 即可，别忘了应该乘逆元。

```cpp
#include <iostream>
#include <algorithm>
#include <unordered_set>
#ifdef ONLINE_JUDGE
#define getchar() (_p==_q&&(_q=(_p=_b)+fread(_b,1,_s,stdin),_p==_q)?-1:*_p++)
#define putchar(x) ((_r-_o<_s)?(*_r++=x):(flush(),_r=_o,*_r++=x))
#endif
#define inline inline __attribute__((always_inline))
#define flush() fwrite(_o,_r-_o,1,stdout),fflush(stdout)
using namespace std;const int _s=1<<20;char _b[_s],_o[_s],*_p=_b,*_q=_b,*_r=_o;template<class T>inline bool fr(T&x){x=0;char c=0;bool f=0;do{if((c=getchar())==-1)return 0;if(c=='-')f=1;}while(c<48||c>57);do {x=x*10+c-48;if((c=getchar())==-1)break;}while(c>47&&c<58);if(f)x=-x;return 1;}template<class T>inline void fw(T x){char _d[40],_l=-1;if(x<0)x=-x,putchar('-');do _d[++_l]=x%10+48;while(x/=10);do putchar(_d[_l]);while(~--_l);}

const int Maxn = 1e6 + 3, Maxk = 2e3 + 3, Mod = 1e8 + 7;
inline int mo(int x) {return x >= Mod ? x - Mod : x;}

int N, M, K;
struct Pt {int x, y;} pt[Maxn];
unordered_set<long long> ust;
inline long long getrnk(int x, int y) {return 1ll * x * (M + 1) + y;}

signed main() {
    // ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    // freopen("1.in", "r", stdin);
    // freopen("1.out", "w", stdout);
    fr(N), fr(M), fr(K);
    for (int i = 1; i <= K; i++) fr(pt[i].x), fr(pt[i].y), ust.insert(getrnk(pt[i].x, pt[i].y));
    sort(pt + 1, pt + K + 1, [](const Pt &a, const Pt &b) {return a.x != b.x ? a.x < b.x : a.y < b.y;});

    int cnt0 = 0;
    for (int i = 1; i <= min(N, M); i++) 
        cnt0 = mo(cnt0 + 1ll * (N - i + 1) * (M - i + 1) % Mod * i % Mod);

    int cnt1 = 0;
    for (int j = 1; j <= K; j++) {
        int t = cnt1;
        int u = pt[j].x, d = N - u, l = pt[j].y, r = M - l;
        auto lgh = [&](int lim, int len1, int len2) {
            cnt1 = mo(cnt1 + (1ll * lim * (lim + 3) >> 1) % Mod);
            if (lim > len1) cnt1 = mo(cnt1 - (1ll * (lim - len1) * (lim - len1 + 1) >> 1) % Mod + Mod);
            if (lim > len2) cnt1 = mo(cnt1 - (1ll * (lim - len2) * (lim - len2 + 1) >> 1) % Mod + Mod);
        };
        lgh(min(M, u), l, r);
        lgh(min(M, d), l, r);
        lgh(min(N, l), u, d);
        lgh(min(N, r), u, d);
        cnt1 = mo(cnt1 - min(l, u) + Mod);
        cnt1 = mo(cnt1 - min(u, r) + Mod);
        cnt1 = mo(cnt1 - min(r, d) + Mod);
        cnt1 = mo(cnt1 - min(d, l) + Mod);
    }

    int cnt2 = 0, cnt3 = 0, cnt4 = 0;
    for (int j = 1; j <= K; j++) {
        for (int k = j + 1; k <= K; k++) {
            auto ox = [](int x)->bool {return x >= 0 && x <= N;};
            auto oy = [](int y)->bool {return y >= 0 && y <= M;};
            auto lgh = [&](int x3, int y3, int x4, int y4) {
                if (!ox(x3) || !oy(y3) || !ox(x4) || !oy(y4)) return;
                bool t1 = ust.count(getrnk(x3, y3)), t2 = ust.count(getrnk(x4, y4));
                cnt2++;
                if (t1) cnt3++;
                if (t2) cnt3++;
                if (t1 && t2) cnt4++;
            };

            auto [x1, y1] = pt[j];
            auto [x2, y2] = pt[k];

            lgh(x1 - (y2 - y1), y1 + (x2 - x1),
                x2 - (y2 - y1), y2 + (x2 - x1));
            
            lgh(x1 + (y2 - y1), y1 - (x2 - x1),
                x2 + (y2 - y1), y2 - (x2 - x1));
            
            int a = (x2 - x1) + (y2 - y1), b = (x2 - x1) - (y2 - y1);
            if ((a & 1) || (b & 1)) continue;
            a >>= 1, b >>= 1;
            lgh(x1 + b, y1 + a,
                x2 - b, y2 - a);
        }
    }
    auto fpow = [](int a, int b)->int {
        int res = 1; for (; b; b >>= 1) {
            if (b & 1) res = 1ll * res * a % Mod;
            a = 1ll * a * a % Mod;
        } return res;
    };
    cnt3 = 1ll * cnt3 * fpow(3, Mod - 2) % Mod;
    cnt4 = 1ll * cnt4 * fpow(6, Mod - 2) % Mod;
    fw((cnt0 - cnt1 + Mod + cnt2 - cnt3 + Mod + cnt4) % Mod), putchar(10);
    flush(), exit(0);
}
```
