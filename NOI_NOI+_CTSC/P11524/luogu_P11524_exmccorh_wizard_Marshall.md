下列讨论中，$a_x$ 表示位置 $x$ 上的积木个数。

首先手模可以得到对于单独的一堆个数为 $c$ 的块：

- 如果 $c$ 是奇数，则 $c$ 个积木左右均匀摊开。

- 如果 $c$ 是偶数，则摊开后唯一的空缺 $0$ 出现在这堆积木原有的位置。

然后我们考虑多个积木最终形成的区间，如果这些区间之间有重叠，则存在 $a_i>1$，显然不是最终情况。

观察重叠区间的变化可以看出，重叠部分（坐标上有 $2$ 块积木）的 $2$ 会分别向左右发送一个 $1$，并且会引起连锁反应，直到填补到某一个 $0$ 的空缺。

实际上，对于多个重叠的部分，最终形态也是一段几乎全部是 $1$ 的区间中存在至多一个 $0$。

由于 $1$ 的个数我们已经知道了（就是重叠部分的 $\sum c$），所以问题变成寻找一个三元组 $(l,r,x)$，表示最终情况是 $a_l = a_{l+1} = \dots = a_{x-1} = a_{x+1} = \dots =a_r =1$，而 $a_x=0$。

（实际上，对于最终区间内没有 $0$ 的情况，也可以视作 $x=l$ 或 $x=r$，因此这里不进行分类讨论）

有一个显然的性质：操作前后积木下标总和不变。

我们已知下标总和 $S$ 和数量总和 $c$，则 $(l,r,x)$ 满足 $r-l+1=c+1$：且：

$$

\dfrac{(l+r)(c+1)}{2} -x=\dfrac{(2l+c)(c+1)}{2} -x=S \\


\dfrac{c^2+c+2cl +2l}{2}=S+x \\

(c+1)l -x = S - \dfrac{c^2+c}{2}


$$

式子右边是已知的。我们设 $x= l + k(0 \le k < c)$，则：

$$

cl-k =  S - \dfrac{c(c+1)}{2}

$$


注意我们钦定区间内无 $0$ 的情况下 $0$ 放置在左端点处，因此 $0 \le k < c$。

此时 $-k \equiv  S - \dfrac{c(c+1)}{2} \pmod{c} $，可唯一求出。

我们维护一个栈存储三元组 $(l,r,x)$，在加入一个新三元组的时候，判断其区间与前者是否重叠，如果重叠则利用 $S'=S_1 + S_2$ 以及 $c' = c_1+c_2$ 计算新的三元组，直到合并到不能再往左拓展。

由于题目给定的询问中，$k$ 从小到大排列，所以线性扫一遍即可。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

#define fi first
#define se second

pair <pair <int, int>, int> check(int S, int c) {
    long long k = - (S - (1ll * c * c + c) / 2);
    k %= c;k += c;k %= c;
    long long l = (S - (1ll * c * c + c) / 2 + k) / c;
    return {{l, l + c}, (int)(l + k)};
}



int E;
pair <int, int> sc[2000005];
pair <pair <int, int>, int> lst[2000005];

int read() {
    char s = getchar();
    while (!isdigit(s)) {
        s = getchar();
    }
    int sum = 0;
    while (isdigit(s)) {
        sum = sum * 10 + s - '0';
        s = getchar();
    }
    return sum;
}
signed main() {
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) {
        int x = read(), c = read();
        pair <pair <int, int>, int> it = check(x * c, c);
        if (!E) {
            sc[++E] = {x * c, c};
            lst[E] = it;
        }else {
            if (it.fi.fi <= lst[E].fi.se) {
                sc[E].fi += x * c;
                sc[E].se += c;
                lst[E] = check(sc[E].fi, sc[E].se);
                while (E > 1 && lst[E].fi.fi <= lst[E - 1].fi.se) {
                    sc[E - 1].fi += sc[E].fi;
                    sc[E - 1].se += sc[E].se;
                    lst[E - 1] = check(sc[E - 1].fi, sc[E - 1].se);
                    E--;
                }
            }else {
                sc[++E] = {x * c, c};
                lst[E] = it;
            }
        }
    }
    int q;
    cin >> q;
    int now = 0, sum = 0;
    while (q--) {
        int k = read();
        while (sum + sc[now].se < k) {
            sum += sc[now].se;
            now++;
        }
        int cnt = k - sum;
        if (cnt <= lst[now].se - lst[now].fi.fi) {
            printf("%lld\n", lst[now].fi.fi + cnt - 1);
        }else {
            printf("%lld\n", lst[now].fi.fi + cnt);
        }
    }
    return 0;
}
```
