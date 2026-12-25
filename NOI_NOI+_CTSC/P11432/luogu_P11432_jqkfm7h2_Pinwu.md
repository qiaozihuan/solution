[题目传送门\~](https://www.luogu.com.cn/problem/P11432)

这道题需要用到[区间 DP](https://oi-wiki.org/dp/interval/)，不会的朋友可以先学下。\
欸？interval 不是间隔的意思吗为什么 OI Wiki 要拿他当区间 DP 的网址啊是我英语不好吗？

嗯首先这个“熄灭区间 $[l_i,r_i]$ 内的水晶灯”是唬人的（很好把我唬住了），从中间开始关灯肯定不会比从一头开始往另一头走着关好。\
所以我们只需要关掉位于 $l_i$ 和 $r_i$ 的两盏灯就好啦。（我竟然没有看出来？！）\
这样就只有 $2n$ 盏灯了，每盏灯记录位置和关灯时间限制就可以了哦。

好多区间啊 $n$ 又是 $5000$，那就想想区间 DP 咯。无非就 $[l,r]$ 内的灯关掉了或 $[l,r]$ 内的灯没关掉嘛，肯定先关两头的灯更好呀，因为守卫关完中间的灯还得往两头跑，先关两头最后就可以直接在中间躺下睡觉啦。

所以 $dp_{l,r}$ 就表示 $[l,r]$ 内的灯还没关掉的最少时间，可是转移的时候怎么才能知道我们亲爱的守卫站哪边呢？哈哈这个简单，加一个 01 维就好啦。$dp_{l,r,0/1}$ 表示 $[l,r]$ 内的灯还没关掉，守卫站在第 $l/r$ 盏灯的位置，而且关掉了这盏灯的最少时间。

转移就简单啦，从 $dp_{l-1,r}$ 和 $dp_{l,r+1}$ 转移就可以啦。
$$dp_{l,r,0}=\max(t_l,\min(dp_{l-1,r,0}+p_l-p_{l-1},dp_{l,r+1,1}+p_{r+1}-p_l))$$
$$dp_{l,r,1}=\max(t_r,\min(dp_{l-1,r,0}+p_r-p_{l-1},dp_{l,r+1,1}+p_{r+1}-p_r))$$

初始化的时候，把 $dp_{1,n,0}$ 设成 $\max(t_1,p_1)$，把 $dp_{1,n,1}$ 设成 $\max(t_n,p_n)$，取答案取 $\min\limits_{i=1}^n dp_{i,i,0}$ 就可以啦，你要是喜欢，取 $\min\limits_{i=1}^n dp_{i,i,1}$，取 $\min\limits_{i=1}^n dp_{i,i,rand\%2}$，乱取，都是可以的哦，反正都是一样的嘛。

你想用滚动数组的话，可以用区间长度和左端点（你要是喜欢用右端点我也没说法）表示区间，这样每个区间都是从长度比他大 $1$ 的区间转移过来的，就能愉快地优化掉一个 $n$ 的空间复杂度啦~

记得按灯位置给灯排序，不然他们会生气，你就甭想 AC 啦！\
还有 `long long`，可别让十年的心血栽在这了呀！\
开了 `long long`，还要开 `%lld` 呀！不然下场可是很惨的！

做完啦\~紫题哦！

表达能力糟糕，希望可以让朋友们看懂，看不懂可以问我的哦。

:::info[愉快的代码时间到啦！]
```cpp line-numbers
#include <cstdio>
#include <algorithm>

#define CAN_I_AC_NO_WAY printf("%lld", ans)
#define MAXN 5000
#define INF 2000000000000000000

typedef long long LL;

template <typename Type>
void cmax(Type &x, const Type y) { if (x < y) x = y; }

template <typename Type>
void cmin(Type &x, const Type y) { if (x > y) x = y; }

class Light {
public:
    LL pos, time;

    bool operator<(const Light rhs) const { return pos < rhs.pos; }
} lights[(MAXN << 1) + 5];

int n;
LL ans, dp[5][(MAXN << 1) + 5][5];

int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; ++i) {
        LL l, r, t;
        scanf("%lld%lld%lld", &l, &r, &t);
        lights[(i << 1) - 1].pos = l;
        lights[i << 1].pos = r;
        lights[(i << 1) - 1].time = lights[i << 1].time = t;
    }
    n <<= 1;
    std::sort(lights + 1, lights + n + 1);
    dp[n & 1][1][0] = std::max(lights[1].pos, lights[1].time);
    dp[n & 1][1][1] = std::max(lights[n].pos, lights[n].time);
    for (int len = n - 1; len >= 1; --len) for (int l = 1; l + len - 1 <= n; ++l) {
        dp[len & 1][l][0] = dp[len & 1][l][1] = INF;
        if (l > 1) {
            cmin(dp[len & 1][l][0], dp[len & 1 ^ 1][l - 1][0] + lights[l].pos - lights[l - 1].pos);
            cmin(dp[len & 1][l][1], dp[len & 1 ^ 1][l - 1][0] + lights[l + len - 1].pos - lights[l - 1].pos);
        }
        if (l + len <= n) {
            cmin(dp[len & 1][l][0], dp[len & 1 ^ 1][l][1] + lights[l + len].pos - lights[l].pos);
            cmin(dp[len & 1][l][1], dp[len & 1 ^ 1][l][1] + lights[l + len].pos - lights[l + len - 1].pos);
        }
        cmax(dp[len & 1][l][0], lights[l].time);
        cmax(dp[len & 1][l][1], lights[l + len - 1].time);
    }
    ans = INF;
    for (int i = 1; i <= n; ++i) cmin(ans, dp[1][i][0]);
    CAN_I_AC_NO_WAY;
    return 0;
}
```
:::

更新日志

2026.11.21 感谢 @[fsp_luogu](/user/1026012) 反馈——昏昏沉沉的我把初始化写成了取 $\min$（我的状态？），已经改成 $\max$ 啦。

再见啦\~
