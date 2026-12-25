##### 题意翻译
这是一道 $2007$ 年 POI 的题目，翻译内容是洛谷这道题的题意翻译。  
在 byteotian 公司搬家的时候，他们发现他们的 $m$ 个大量的精密砝码的搬运是一件恼人的工作。公司有 $n$ 个固定容量的容器可以装这些砝码。他们想装尽量多的砝码以便搬运，并且丢弃剩下的砝码。

每个容器可以装的砝码数量没有限制，但是他们能够装的总重量不能超过每个容器的限制。第 $i$ 个容器允许装下的砝码总重为 $w_i$。一个容器也可以不装任何东西。

此外，这些砝码有一个特征。对于任意两个砝码 $i$，$j$，它们的重量成倍数关系，即 $m_i\mid{m_j}$ 或者 $m_j\mid{m_i}$ 或者两者都成立（即重量相等）。
##### 数据结构
###### 数组
所有的混合进制数都可以用高精度数组存储，最多需要 $\log{10^9}=30$ 个下标的空间。
##### 算法
- 搜索
- 贪心
- 进制
###### 搜索
用搜索进行减法的退位，如果这一位够减，就减这一位。如果这一位不够减，就不断往前一位找，直到找到可以退位到这一位、使这一位够减的位。
###### 贪心
把砝码从小到大排序，先装重量小的砝码，因为装的砝码的重量越小，装的砝码数量越多。
###### 进制
可以把 $w_i$ 的第 $j$ 位改成从小到大排序并去重后的 $m_j$ 进制。我们拿输入样例举例。$w_1=13=1\times12+0\times4+0\times2+1$。因为 $1$ 一定装不下任何砝码，所以我们把 $1$ 忽略掉。我们可以得到一个混合进制的数：$100$。$w_2=9=0\times12+2\times4+0\times2+1$。因为 $1$ 一定装不下任何砝码，所以我们把 $1$ 忽略掉。我们可以得到一个混合进制的数：$010$。这两个数加到一起就是容器允许装下砝码的总重的混合进制：$110$。
##### 过程分析
1. 把 $m$ 数组**排序**。
2. 找到所有的 $m_j$ **进制**。
3. 把 $w_i$ **转成** $m_j$ 进制。
4. 找到每个进制都在混合进制数的**第几位**。
5. 找到**最多能把几个砝码放进容器**。
##### 代码
```
#include <cstdio>
#include <algorithm>
using namespace std;
const int max_n = 110000, max_log_1e9 = 40;
inline int n, m, w[max_n], mm[max_n], ans;
inline int jz[max_log_1e9], len, temp;
inline int mjz[max_log_1e9], nu[max_n], d;
int f(int y) {
    if (y > len)
        return 0;
    if (mjz[y]) {
        mjz[y]--;
        return 1;
    }
    if (f(y + 1)) {
        mjz[y] += jz[y + 1] / jz[y];
        mjz[y]--;
        return 1;
    } else
        return 0;
}
int main() {
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= n; ++i) 
        scanf("%d", &w[i]);
    for (int j = 1; j <= m; ++j) 
        scanf("%d", &mm[j]);
    sort(mm + 1, mm + m + 1);
    for (int i = 1; i <= m; ++i)
        if (mm[i] != mm[i - 1])
            jz[++len] = mm[i];
    for (int i = 1; i <= n; ++i) {
        temp = w[i];
        for (int j = len; j >= 1; j--) {
            mjz[j] += temp / jz[j];
            temp %= jz[j];
        }
    }
    for (int i = 1; i <= m; ++i) {
        if (mm[i] != mm[i - 1])
            ++d;
        nu[i] = d;
    }
    for (int i = 1; i <= m; ++i)
        if (f(nu[i]))
            ans = i;
        else
            break;
    printf("%d\n", ans);
    return 0;
}
```
