有一个长度为质数 $p$ 的数组（下标从 $0$ 到 $p-1$），两人轮流选没选过的下标赋值，值要在 $0$ 到 $n-1$ 之间（$n \le p-1$）。  
最终要满足：数组所有元素的“加权和”能被 $p$ 整除（加权和 $= p_i \times n^i$，再把所有结果加起来）。  
因为 $p$ 是质数，且 $n \le p-1$，所以有个数学结论：$n^{(p-1)}$ 除以 $p$ 余 $1$（不用记原理，知道能用就行）。  
还有个“二次剩余”判断：算 $n^{((p-1)/2)}$ 除以 $p$ 的余数，要么余 $1$（叫二次剩余），要么余 $p-1$（相当于余 $-1$，叫非剩余）—— 这是我们配对策略的核心依据。  
情况 1：$n$ 是二次剩余。  
对手选了一个下标 $i$，赋值 $x$，我们就选它的配对下标，赋值 $(n-1 - x)$（如果算出来是负数，就加 $n$ 变成正数）。  
比如 $n=3$，对手赋值 $1$，我们赋值 $3-1-1=1$；对手赋值 $2$，我们赋值 $3-1-2=0$。  
情况 2：$n$ 是非二次剩余（余 $-1$）。  
对手选了一个下标 $i$，赋值 $x$，我们就选它的配对下标，赋值 $x$（直接抄对手的数）。  
比如对手赋值 $2$，我们也赋值 $2$；对手赋值 $0$，我们也赋值 $0$。
```cpp
#include <cstdio>
#include<iostream>
#include <unordered_set>
using namespace std;

const int MAX_P = 1e5 + 5;
int val[MAX_P];                  // 存每个下标的值
unordered_set<int> used;         // 存已经用过的下标
unordered_set<int> unpaired;     // 存“用过但没配对”的下标（关键优化）
int p, n, k;
bool is_residue;                 // 是否是二次剩余

// 快速幂：算 (base^exponent) % modu，不用理解细节，会用就行
long long qpow(long long base, long long exponent, long long modu) {
    long long res = 1;
    base %= modu;
    while (exponent > 0) {
        if (exponent % 2 == 1) res = (res * base) % modu;
        base = (base * base) % modu;
        exponent /= 2;
    }
    return res;
}

// 判断n是不是二次剩余
void check_residue() {
    long long res = qpow(n, k, p);
    is_residue = (res == 1);  // 余1就是剩余，否则是非剩余
}

// 找一个下标的配对下标
int get_pair(int x) {
    return x < k ? x + k : x - k;
}

int main() {
    // 加速输入输出
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // 读入p和n
    scanf("%d%d", &p, &n);
    k = (p - 1) / 2;
    check_residue();

    // 第一步：选p-1，赋值0
    int first_idx = p - 1;
    printf("%d 0\n", first_idx);
    fflush(stdout);
    used.insert(first_idx);
    val[first_idx] = 0;
    int step = 1;  // 记录已经走了几步

    // 直到所有下标都用完
    while ((int)used.size() < p) {
        if (step % 2 == 1) {  // 对手的回合（我们走了第一步，奇数步是对手）
            int i, x;
            scanf("%d%d", &i, &x);  // 读对手选的下标和值
            used.insert(i);
            val[i] = x;
            unpaired.insert(i);     // 把对手的下标加入未配对集合
            step++;
        } else {  // 我们的回合
            // 从未配对集合里拿一个对手的下标
            int opp_idx = *unpaired.begin();
            unpaired.erase(opp_idx);  // 对手的下标要配对了，从集合里删掉

            // 找我们要选的配对下标
            int my_idx = get_pair(opp_idx);
            int my_val;

            // 按二次剩余情况赋值
            if (is_residue) {
                my_val = (n - 1 - val[opp_idx]) % n;
            } else {
                my_val = val[opp_idx] % n;
            }
            // 确保值是非负的
            if (my_val < 0) my_val += n;

            // 输出我们的操作，刷新缓冲区
            printf("%d %d\n", my_idx, my_val);
            fflush(stdout);
            used.insert(my_idx);
            val[my_idx] = my_val;

            step++;
        }
    }

    return 0;
}
```
