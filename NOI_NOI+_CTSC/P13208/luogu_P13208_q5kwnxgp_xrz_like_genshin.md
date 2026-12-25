# [P13208](https://www.luogu.com.cn/problem/P13208) 题解

**喵**！

NOIP 模拟赛 T2。

## 思路

首先，如果所有的柱子都是一个点的话，那么条件是很好得出来的，一个柱子 $(x, y)$ 能被看见当且仅当 $\gcd(x,y)=1$，特殊的是由于 $x=1$ 或 $y=1$ 时只有第一个能被看到，所以下面先不讨论 $x=1$ 或 $y=1$ 或 $\gcd(x,y)\not=1$ 的情况，最后再加上贡献即我们先将 $N$ 减去 $1$，最后再给答案加上 $2$。

那这时柱子都有了半径该怎么办呢？其实根据这个方阵结构我们可以有一点发现（upd 这里图画错了，没有把 $x=0$ 或 $y=0$ 的柱子画进去，但表达的意思相近）。

![1](https://cdn.luogu.com.cn/upload/image_hosting/1kfqxi24.webp)

你可以发现，如果一个从原点开始的过圆心的线段（即我们的视线）被其它的圆遮住的话，这个圆与线段中一点的中心对称的另一个圆，一定在另一边遮住过圆心的射线。这样的话，我们发现就完全看不到这个圆了。也就是说，看不到圆心，就肯定看不到整个圆，故我们只用考虑能看到多少个圆的圆心即可。

那么现在我们该如何判断从原点开始的到 $(x,y)$ 的线段有没有被遮住呢？因为 $\gcd(x,y)=1$，所以只用判断直线 $\frac{y}{x}X-Y=0$ 与矩阵内的其他圆是否有交，根据点到直线距离公式，这个条件可以抽象为：

$$
\forall (A,B), \frac{\lvert\frac{y}{x}A-B\rvert}{\sqrt{(\frac{y}{x})^2+1}} \gt\frac{R}{10^6}
$$

现在开始推式子环节，上面的条件可以转为：

$$
\forall (A,B), \frac{\lvert\frac{y}{x}A-B\rvert}{\sqrt{\frac{x^2+y^2}{x^2}}} \gt\frac{R}{10^6} \\
\forall (A,B), \frac{\frac{\lvert{yA-xB}\rvert}{x}}{\frac{\sqrt{x^2+y^2}}{x}} \gt\frac{R}{10^6} \\
\forall (A,B), \frac{\lvert{yA-xB}\rvert}{\sqrt{x^2+y^2}} \gt\frac{R}{10^6}
$$

因为 $A,B,x,y$ 均为整数，且 $\gcd(x,y)=1$，根据裴蜀定理，$\lvert{yA-xB}\rvert$ 的最小值为 $1$，故上式可化为：

$$
\frac{1}{\sqrt{x^2+y^2}} \gt\frac{R}{10^6} \\
\frac{1}{x^2+y^2} \gt\left(\frac{R}{10^6}\right)^2 \\
x^2+y^2 \lt\left(\frac{10^6}{R}\right)^2
$$

设 $a=\frac{10^6}{R}$，现在，我们将答案运用得的出的推导写出来：

$$
ans=\sum\limits_{x=1}^{n}\sum\limits_{y=1}^{n}[x^2+y^2\lt a^2][\gcd(x,y)=1]
$$

考虑莫比乌斯反演，得：

$$
ans=\sum\limits_{x=1}^{n}\sum\limits_{y=1}^{n}[x^2+y^2\lt a^2]\sum\limits_{d\mid x,d\mid y} \mu(d) \\
ans=\sum\limits_{d=1}^{n}\mu(d)\sum\limits_{x=1}^{\lfloor\frac{n}{d}\rfloor}\sum\limits_{y=1}^{\lfloor\frac{n}{d}\rfloor}[d^2x^2+d^2y^2\lt a^2] \\
ans=\sum\limits_{d=1}^{n}\mu(d)\sum\limits_{x=1}^{\lfloor\frac{n}{d}\rfloor}\sum\limits_{y=1}^{\lfloor\frac{n}{d}\rfloor}[y^2\lt\frac{a^2}{d^2}-x^2] \\
ans=\sum\limits_{d=1}^{n}\mu(d)\sum\limits_{x=1}^{\lfloor\frac{n}{d}\rfloor}\left\lfloor\min\left(\frac{n}{d},\sqrt{\max(0,\frac{a^2}{d^2}-x^2-eps})\right)\right\rfloor
$$

这边的 $eps$ 为一个接近 $0$ 的极小值，要减去 $eps$ 是为了防止出现取等。

这时我们发现，当 $x\gt \lfloor\frac{a}{d}\rfloor$ 时对答案没有贡献，故我们只用将 $x$ 枚举到 $\min(\lfloor\frac{n}{d}\rfloor,\lfloor\frac{a}{d}\rfloor)$。同理，由于要向下取整，$d^2 \gt a^2$ 时肯定没贡献，只用将 $d$ 枚举到 $\min(n,a)$ 即可。

故时间复杂度为调和级数，即 $\text{O}(\min(a,n)\ln\min(a,n))$。空间复杂度由于需要预处理出 $\mu(d)$，故为 $\text{O}(a)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define ld long double

using namespace std;

const int N = 1e6 + 5;
const ld eps = 1e-7; // 这提的精度卡的好死。

int t, n, r, tot, ans, mu[N], p[N], vis[N];
ld a;

void Solve(int c){
    cin >> n >> r;
    a = 1e6 / r;
    n--; // 先不考虑 x=1 或 y=1，因为它们会影响我们的 gcd 的求解。
    int x = min(n, (int)a);
    ans = 0;
    for(int d = 1; d <= (x + eps); ++d){
        for(int i = 1; i < (x / d + eps); ++i){ // 这边加上 eps 是防止精度误差造成的向下取整错误，也为了避免 sqrt 报错。
            ans += mu[d] * min(n / d, (int)sqrt(a * a / (d * d) - 1.0 * i * i - eps));
        }
    }
    cout << "Case #" << c << ": " << (ans += 2) << '\n'; // 最后要加上 x=1 或 y=1 的情况
}

void Init(){ // 预处理 mu 函数
    mu[1] = 1;
    for(int i = 2; i < N; ++i){
        if(!vis[i]){
            mu[i] = -1;
            p[++tot] = i;
        }
        for(int j = 1; j <= tot && i * p[j] < N; ++j){
            vis[i * p[j]] = 1;
            if(i % p[j] == 0){
                mu[i * p[j]] = 0;
                break;
            }
            mu[i * p[j]] = -mu[i];
        }
    }
}

signed main(){
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> t;
    Init();
    for(int i = 1; i <= t; ++i){
        Solve(i);
    }
    return 0;
}
```

管理审核辛苦了！
