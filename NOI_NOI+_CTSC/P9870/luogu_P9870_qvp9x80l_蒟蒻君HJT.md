实习摸鱼想的，感觉是一道有点意思但是不算很难的题目，思路跟目前题解都不完全一样（不过数学本质应该是一样的）。

首先看一下这个条件，首尾一定会有 $x_1$ 与 $y_1$ 的配对和 $x_n$ 与 $y_m$ 的配对，所以 $x_1-y_1$ 和 $x_n-y_m$ 的正负性必须相同，不妨设 $x_1<y_1$。然后其他的每个 $x_i$ 也都必须小于它对应的 $y_j$。

然后一个 $\Theta(Tnm+\displaystyle\sum (k_x+k_y))$ 的二维 dp 应该是很好想的，这里就不赘述了。

这时候感觉这个 dp 没什么前途，因为每个状态都依赖它前面的三个状态，优化不了。那么这里我们可以看一下特殊性质：$x_1<y_1$ 且 $x_n$ 是 $X$ 中唯一最小值，$y_m$ 是 $Y$ 中唯一最大值。这说明了什么？假设我们能使得 $x_{1\sim n}$ 与 $y_{1\sim t}$ 匹配（$t<m$），并且 $y_{(t+1)\sim m}$ 都大于 $x_n$，那么整个序列也能匹配。然后你会发现第二个条件其实可以简化为 $Y$ 的最小值大于 $x_n$，因为 $y_{1\sim t}$ 里的每个 $y_i$ 也都必然和 $X$ 中的元素产生过匹配，而 $x_n$ 恰好是 $X$ 的唯一最小值，所以 $\forall i\in[1, t]:y_i>x_{?}>x_n$。

这就启发了我们一件事：如果有特殊性质的话，我们可以从 $y_1$ 开始贪心地匹配 $X$，直到某个 $t(t\leq m)$ 使得 $x_{1\sim n}$ 与 $y_{1\sim t}$ 匹配，这时再检查一下最小值就做完了。

具体怎么做呢？我们先看 $y_{1}$ 最多匹配到哪里：$x_1,x_2\cdots x_{s_1-1}$，遇到了 $x_{s_{1}}\geq y_1$，则 $y_1$ 一定不可能匹配到 $x_{s_{1}}$。我们需要找到，$y_1$ 右边第一个 $y_{k_1}$ 使得 $y_{k_1}>x_{s_1}$，如果找不到，那显然无解；否则，$y_{k_1}$ 会成为第一个**有可能**匹配到 $x_{s_{1}}$ 的 $Y$ 中的元素。

为什么是“有可能”？因为要想让 $y_{k_1}$ 去和 $x_{s_1}$ 匹配，首先得让 $y_{1\sim k_1}$ 的元素都能和某个 $x_{s_1}$ 之前的 $x_i$ 匹配才行，这里就有个必要条件：$\min\{y_{1\sim k_1}\}>\min\{x_{1\sim s_1}\}$，然后你会发现它其实也是充分条件。

为什么？因为假设 $\min\{y_{1\sim k_1}\}>\min\{x_{1\sim s_1}\}=x_{c_1},1\leq c_1\leq s_1-1$，我们先让 $x_{1\sim c_1}$ 和 $y_1$ 匹配，然后由于 $x_{c_1}$ 是最小值，$y_{1\sim k_1}$ 都大于 $x_{c_1}$，所以可以让 $y_{2\sim k_1}$ 都去和 $x_{c_1}$ 匹配，然后 $y_{k_1}$ 再依次和 $x_{c_1+1\sim s_1}$ 匹配，由于 $y_{k_1}>y_1>\max\{x_{1\sim s_1-1}\},y_{k_1}>x_{s_1}$，这一定是能成功的。

之后归纳地，假设 $\forall j\in[1,i]:x_{1\sim s_j-1}$ 能和 $y_{1\sim k_{j-1}}$ 匹配，且 $y_{k_{i-1}}\leq x_{s_i}<y_{k_{i}}$，要想让 $y_{1\sim k_i}$ 能匹配 $x_{1\sim s_i}$，$\min\{y_{k_{i-1}\sim k_i}\}>\min\{x_{1\sim s_i}\}$ 是必要条件，同样地这也是充分条件，因为我们假设 $\min\{x_{1\sim s_i}\}$ 在 $x_{s_{j-1}\sim s_j}$ 中间，根据归纳我们知道 $y_{1\sim k_{j-1}}$ 能从 $x_1$ 一直匹配到 $\min\{x_{1\sim s_i}\}$，然后再让 $y_{k_{j-1}\sim k_i}$ 匹配 $\min\{x_{1\sim s_i}\}$，最后让 $y_{k_i}$ 从 $\min\{x_{1\sim s_i}\}$ 一直匹配到 $x_{s_i}$，这几步一定是可以实现的，因为 $\min\{x_{1\sim s_i}\}$ 是前缀最小值，而 $x_{s_i},y_{k_i}$ 必然为前缀最大值。

整个过程中我们只需要不断右移指向 $X$ 和 $Y$ 的指针并进行充要条件的判定就可以了，只要最终能把 $X$ 都匹配完就一定有解。

这个过程想清楚之后，正解就呼之欲出了：我们可以从左往右/从右往左分别进行这一贪心过程，如果某种方法无法把 $X$ 匹配完，或者途中充要条件失败了，则无解。否则，我们考虑一件事：左右两边在 $Y$ 上贪心时是不会交叉的，严谨地说，我们在左边得到的 $y_{k_p}$ 和在右边得到的 $y_{k'_{p'}}$ 一定满足 $k_p\leq k'_{p'}$，因为 $y_1,y_{k_1},y_{k_2}\cdots$ 是一列严格递增的前缀最大值，$y_{p},y_{k'_{1}},y_{k'_{2}}$ 是一列严格递增的后缀最大值，它们都会被整个 $Y$ 的最大值给“挡住”（不论最大值出现一次还是多次，可以自己思考一下）。

然后想到我们可以把 $y_{1\sim k_p}$ 匹配到的 $X$ 的左半部分和 $y_{k'_{p'}\sim m}$ 匹配到的 $X$ 的右半部分拼起来，然后中间可能还有一段。当然这个拼不是随便就能拼的，首先 $X$ 的左右部分不能交叉，也就是说我们还得求出 $y_{1\sim k_p}$ 能匹配掉的 $X$ 的最短的前缀。为什么只需要求出最短的前缀？注意因为 $y_{1\sim k_p}$ 能匹配掉整个 $X$，而 $y_{k_p}$ 又是前缀最大值，所以必然有 $y_{k_p}$ 大于 $X$ 中的所有元素，因此只要 $y_{1\sim k_p}$ 能匹配掉 $X$ 的长为 $L$ 的前缀，那么它也一定能匹配掉比 $L$ 更长的所有前缀。

这个要怎么求呢？还是可以发现一个必要条件：先找到 $\min\{y_{1\sim k_p}\}$，然后找到最小的 $i$ 满足 $x_i<\min\{y_{1\sim k_p}\}$，可以得出 $\min\{y_{1\sim k_p}\}$ 匹配的前缀不可能短于 $i$，否则 $\min\{y_{1\sim k_p}\}$ 没法匹配；另一方面这个前缀也必然可以做到，原因可以自己思考一下，和前面的推导几乎是完全一致的。我们记这个最短的前缀为 $x_{1\sim L}$。类似的，求出 $y_{k'_{p'}\sim m}$ 能匹配掉的最短的后缀 $x_{R\sim n}$。

之后分为两种情况：

1. $k_p=k'_{p'}$，则 $L\leq R$ 即可。

2. $k_p<k'_{p'}$，同样也需要 $L\leq R$，但是不止于此，因为我们还有中间的 $y_{k_p+1\sim k'_{p'}-1}$ 没匹配，它们**有可能**匹配到的 $X$ 的范围是 $x_{L\sim R}$，那么又有一个必要条件：$\min\{y_{k_p+1\sim k'_{p'}-1}\}>\min\{x_{L\sim R}\}$，同时这恰好也是充分条件，因为前面说过 $y_{k_p}$ 和 $y_{k'_{p'}}$ 大于 $X$ 中的所有元素，我们可以让 $y_{k_p}$ 从 $x_L$ 匹配到 $\min\{x_{L\sim R}\}$，再让 $y_{k_p+1\sim k'_{p'}-1}$ 匹配 $\min\{x_{L\sim R}\}$，最后让 $y_{k'_{p'}}$ 从 $\min\{x_{L\sim R}\}$ 匹配到 $x_R$ 即可。

然后就没了，按照上述说明模拟，朴素的实现时间复杂度就是 $\Theta(T(n+m)+\displaystyle\sum (k_x+k_y))$，贴个代码（目前是不作弊的最优解）：

```cpp
/**
 * Author: Remosk
 * Date: 2026-07-28
 * Problem: Luogu P9870
 */

#include <bits/stdc++.h>

int c, ori_n, ori_m, q;
int ori_x[500005], ori_y[500005], real_x[500005], real_y[500005], ans[105], ans_count = 0;

int read() {
    int x = 0;
    char c = getchar();
    while (!isdigit(c)) {
        c = getchar();
    }
    while (isdigit(c)) {
        (x *= 10) += c - '0';
        c = getchar();
    }
    return x;
}

void work() {
    if (real_x[1] == real_y[1] || real_x[ori_n] == real_y[ori_m]) {
        ans[++ans_count] = 0;
        return ;
    }
    if ((real_x[1] > real_y[1] && real_x[ori_n] < real_y[ori_m]) || (real_x[1] < real_y[1] && real_x[ori_n] > real_y[ori_m])) {
        ans[++ans_count] = 0;
        return ;
    }
    int *x = real_x, *y = real_y;
    int n = ori_n, m = ori_m;
    if (real_x[1] > real_y[1]) {
        std::swap(x, y);
        std::swap(n, m);
    }
    int left_least, left_most = 0, right_least, right_most = n + 1, left_cur, right_cur;
    left_cur = 1;
    int x_min = 1e9;
    while (true) {
        if (left_most == n) {
            break;
        }
        ++left_most;
        x_min = std::min(x_min, x[left_most]);
        if (y[left_cur] > x[left_most]) {
            continue;
        }
        int tmp_y_min = 1e9;
        while (left_cur <= m) {
            tmp_y_min = std::min(tmp_y_min, y[left_cur]);
            if (y[left_cur] <= x[left_most]) {
                ++left_cur;
            } else {
                break;
            }
        }
        if (left_cur == m + 1) {
            ans[++ans_count] = 0;
            return ;
        } 
        if (tmp_y_min <= x_min) {
            ans[++ans_count] = 0;
            return ;
        }
    }
    int y_min = 1e9;
    for (int i = 1; i <= left_cur; ++i) {
        y_min = std::min(y_min, y[i]);
    }
    for (int i = 1; i <= left_most; ++i) {
        if (x[i] < y_min) {
            left_least = i;
            break;
        }
    }
    right_cur = m;
    x_min = 1e9;
    while (true) {
        if (right_most == 1) {
            break;
        }
        --right_most;
        x_min = std::min(x_min, x[right_most]);
        if (y[right_cur] > x[right_most]) {
            continue;
        }
        int tmp_y_min = 1e9;
        while (right_cur >= 1) {
            tmp_y_min = std::min(tmp_y_min, y[right_cur]);
            if (y[right_cur] <= x[right_most]) {
                --right_cur;
            } else {
                break;
            }
        }
        if (right_cur == 0) {
            ans[++ans_count] = 0;
            return ;
        } 
        if (tmp_y_min <= x_min) {
            ans[++ans_count] = 0;
            return ;
        }
    }
    y_min = 1e9;
    for (int i = m; i >= right_cur; --i) {
        y_min = std::min(y_min, y[i]);
    }
    for (int i = n; i >= right_most; --i) {
        if (x[i] < y_min) {
            right_least = i;
            break;
        }
    }
    if (left_cur == right_cur) {
        if (left_least <= right_least) {
            ans[++ans_count] = 1;
            return ;
        } else {
            ans[++ans_count] = 0;
            return ;
        }
    } else {
        if (left_least > right_least) {
            ans[++ans_count] = 0;
            return ;
        }
        y_min = 1e9;
        for (int i = left_cur + 1; i <= right_cur - 1; ++i) {
            y_min = std::min(y_min, y[i]);
        }
        x_min = 1e9;
        for (int i = left_least; i <= right_least; ++i) {
            x_min = std::min(x_min, x[i]);
        }
        if (x_min < y_min) {
            ans[++ans_count] = 1;
            return ;
        } else {
            ans[++ans_count] = 0;
            return ;
        }
    }
}

void solve() {
    c = read(); 
    ori_n = read();
    ori_m = read();
    q = read();
    for (int i = 1; i <= ori_n; ++i) {
        ori_x[i] = read();
    }
    for (int i = 1; i <= ori_m; ++i) {
        ori_y[i] = read();
    }
    for (int i = 1; i <= ori_n; ++i) {
        real_x[i] = ori_x[i];
    }
    for (int i = 1; i <= ori_m; ++i) {
        real_y[i] = ori_y[i];
    }
    work();
    for (int i = 1; i <= q; ++i) {
        for (int j = 1; j <= ori_n; ++j) {
            real_x[j] = ori_x[j];
        }
        for (int j = 1; j <= ori_m; ++j) {
            real_y[j] = ori_y[j];
        }
        int new_x_count = 0, new_y_count = 0;
        new_x_count = read(), new_y_count = read();
        for (int j = 1; j <= new_x_count; ++j) {
            int p = read(), v = read();
            real_x[p] = v;
        }
        for (int j = 1; j <= new_y_count; ++j) {
            int p = read(), v = read();
            real_y[p] = v;
        }
        work();
    }
    for (int i = 1; i <= q + 1; ++i) {
        printf("%d", ans[i]);
    }
    printf("\n");
}

int main() {
    solve();
    return 0;
}
```
