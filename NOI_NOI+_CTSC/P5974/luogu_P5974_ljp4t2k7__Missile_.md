## 前言

这是一篇模拟退火的题解，而非正解。因为我太菜了不会正解 /ll

模拟退火调参太恶心了。

题意很简洁了，这里不再赘述。

## 思路

我们先考虑直接退火。考虑随机一个坐标 $(x, y)$，求出第 $k$ 近的点的距离，则对于当前随机的坐标，答案就是这个距离。最后当然是取最小值了。

但是，这道题真的这么简单吗？交一下，发现这样根本过不了。我们大胆猜测，对于每个题目给的点，我们作为初始点跑一遍模拟退火。但这样正确性并不高，因为还没有枚举完所有点作为初始点就到 $1$ 秒了。接下来，我们考虑使用一个随机打乱函数乱搞。

## shuffle 函数

`shuffle` 函数于 C++11 引入，效用同 `random_shuffle`，即随机打乱序列。时间复杂度为 $O(n)$。

当我们想要随机打乱一个序列，只需要使用以下代码：

```cpp
mt19937 gen(time(0));

...

shuffle(a + 1, a + n + 1, gen);
```

因此，`shuffle` 函数需要与 `mt19937` 一起使用。对比 `random_shuffle`，它的优点在于，`shuffle` 的随机性更好。

回到本题，我们考虑将所有初始给的点打乱一下，再对每个点作为初始点跑退火。交上去发现正确性有所提高。

## 代码

:::info[code]

```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
using dl = double;

const int N = 505;
const dl eps = 1e-13, D = 0.997, I = 1.0;
const ll MAX_ = 2147483648;

ll n, m;
int p[N];
dl ansx, ansy, x, y, ans = -4e9, now = -4e9, Maxx, Maxy, Minx = 1e9, Miny = 1e9, len, b[N];
mt19937 gen(time(0));

struct tp{
    dl x, y;
} a[N];

inline dl rng(dl C){
    return C * (gen() * 2.0 - gen.max()); // 随机一个 -C * gen.max() 到 C * gen.max() 的数
}

dl calc(dl x, dl y){
    for(int i = 1; i <= n; i++){
        b[i] = (x - a[i].x) * (x - a[i].x) + (y - a[i].y) * (y - a[i].y);
    }
    sort(b + 1, b + n + 1);
    return sqrt(b[m]); // 排序后第 m 近的距离
}

inline void SA(){
    dl C = 9.3e7;
    while(((double)clock() / CLOCKS_PER_SEC) < 0.992 && C > eps){
        dl x_ = x + rng(C), y_ = y + rng(C);
        if(x_ < Minx || y_ < Miny || x_ > Maxx || y_ > Maxy){ // 选的坐标超出范围了，肯定不优
            C *= D;
            continue;
        }
        dl ans_ = calc(x_, y_);
        dl delta = now - ans_;
        if(ans_ < ans){
            ans = ans_;
            ansx = x_, ansy = y_;
        }
        if(delta > 0 || gen() < exp(1.0 * delta / C) * gen.max()){ // 更优就接受，否则概率接受
            x = x_, y = y_;
            now = ans_;
        }
        C *= D;
    }
}

int main(){
    ios::sync_with_stdio(false), cin.tie(0);
    cin >> n >> m;
    for(int i = 1, x_, y_; i <= n; i++){
        p[i] = i;
        cin >> x_ >> y_;
        a[i] = {x_, y_};
        ansx += x_, ansy += y_;
        Minx = min(Minx, a[i].x);
        Maxx = max(Maxx, a[i].x);
        Miny = min(Miny, a[i].y);
        Maxy = max(Maxy, a[i].y); // 求出点的范围
    }
    shuffle(p + 1, p + n + 1, gen); // 打乱
    ansx /= (1.0 * n);
    ansy /= (1.0 * n);
    ans = now = calc(ansx, ansy);
    for(int i = 1; i <= n && ((double)clock() / CLOCKS_PER_SEC) < 0.992; i++){
        x = a[p[i]].x, y = a[p[i]].y; // 打乱后的 x, y
        now = calc(x, y);
        if(now < ans){
            ans = now;
            ansx = x, ansy = y;
        }
        SA(); // 这个坐标作为起点跑模拟退火
    }
    while(((double)clock() / CLOCKS_PER_SEC) < 0.99){ // 最后再跑一会
        x = ansx, y = ansy;
        now = ans;
        SA();
    }
    cout << fixed << setprecision(8) << ans;
    cout << '\n';
    cout << fixed << setprecision(6) << ansx << ' ' << ansy;
    return 0;
}
```

:::


## 后记

这道题主要难在模拟退火的调参上，参数可以用一下我的。如果过不了，可以多交几发（当然不要交太多发，一下过不了等一会再交）。

[AC 记录](https://www.luogu.com.cn/record/312046813)
