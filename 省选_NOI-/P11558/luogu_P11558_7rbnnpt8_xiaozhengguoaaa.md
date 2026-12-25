### 第一篇紫题题解！

你敢信这是我随机跳题跳出来的。

# 主要思路

和谐数列定义就是除首尾外，每个数等于左右两数之和，也就是 $a_i = a_{i-1}+a_{i+1}$。简单移项得到递推式 $a_{i+1}=a_i-a_{i-1}$。

先手动往后推几项，看看有没有规律。

设首两项 $a_1=p,\ a_2=q$，一步步算下去，发现数列每 $6$ 项就循环一次，周期是 $6$。也就是说整个数列所有位置的值，都能只用 $p$ 和 $q$ 两个变量表示，而且按下标对 $6$ 取模，总共就六种表达式。

$n$ 个未知数的数列本质上只有两个变量 $p,\ q$。

题目要求最小化 $\sum|a_i-b_i|$，把刚才推出来的 $a_i$ 表达式全部代入，再按照下标 $i \bmod 6$ 分成 $6$ 类。

整理每一类的绝对值式子后，我做了变量整合。

令 $d=p$，剩下另一个变量是 $q$。把式子重新归类：
- 一部分式子只和 $d$ 有关，单独拎出来做成数组 $x$；
- 一部分式子只和 $q$ 有关，做成数组 $y$；
- 还有一部分式子是 $|q - (d+z)|$ 的形式，统一做成数组 $z$。

此时总代价就拆成了三块：只含 $d$ 的绝对值和、只含 $q$ 的绝对值和、以及结合了 $d$ 与 $q$ 的绝对值和。

我们注意且通过做题经验可知：给定一组数，让所有数到某个数的绝对值和最小，这个数应该是取数组的中位数。

现在固定住变量 $d$，那问题就只剩变量 $q$ 了。观察后两类代价：一类是 $\sum|q-y|$，一类是 $\sum|q-(d+z)|$，相当于把 $y$ 数组和整体加上 $d$ 后的 $z$ 数组合并，再找合并数组的中位数作为最优的 $q$，此时这两部分的和就能取到最小。

所以我们不难知道只要枚举 $d$，对每个 $d$ 算出对应的最小总代价就行，最终只需要找最优的 $d$。

数据范围开到 $n=3\times10^5$，暴力枚举 $d$ 肯定不行，而且每次算绝对值和也不能遍历一遍。所以先做预处理：
1. 按照模 $6$ 规则，把原数组 $b$ 拆分、正负变换，分别存入 $x,\ y,\ z$ 三个数组；
2. 对三个数组分别排序，同时算出前缀和数组 $u,\ v,\ w$。

有了排序数组加前缀和，就能写一个函数快速计算：给定一组有序数组和一个目标值，$O(\log n)$ 算出这组数到目标值的绝对值总和，也就是代码里的 `cst` 函数。

现在需要把有序的 $y$ 和偏移后的有序 $z$ 合并，找中位数（也就是合并后第 $k$ 小的数）。

如果真的把两数组合并，时间复杂度会炸。所以我写了二分版本的 `kth` 函数：在两个有序数组上二分划分位置，不用实际合并，直接算出合并后第 $k$ 位的值，保证这一步效率足够。

现在我们得到了函数 $F(d)$：输入一个 $d$，输出当前 $d$ 能取到的全局最小总代价。

结合式子形态能判断出：$F(d)$ 是先减后增的凸函数，这种单峰函数用三分求最小值是最优选择。

设定 $d$ 的值域上下界，不断三分缩小区间。因为是整数域三分，最后区间缩到很小的时候，直接暴力遍历区间内所有整数，挨个算 $F(d)$ 取最小值，避免整数三分的边界坑。

### 所以代码分为以下几步：

1. 读入数据，按下标模 $6$ 规则拆分、正负转换，得到 $x,\ y,\ z$；
2. 三组数组排序，预处理前缀和；
3. 三分枚举自变量 $d$，每次调用 $F(d)$：
   - 先算仅和 $d$ 相关的代价；
   - 再用一个函数求出 $y,\ z$ 合并后的最优中位数；
   - 累加剩余两部分代价，得到当前 $d$ 的总代价；
4. 三分收敛后遍历小区间，取出最小代价，输出答案。

:::info[数学推导]
$$
\forall\ i\in[2,n-1],\quad a_i = a_{i-1} + a_{i+1}
$$
$$
a_{i+1} - a_i + a_{i-1} = 0
$$
特征方程：
$$
\lambda^2 - \lambda + 1 = 0
$$
$$
\lambda = \frac{1\pm\sqrt{-3}}{2}
$$

令 $a_1=p,\ a_2=q$，则：
$$
\begin{cases}
a_1 = p\\
a_2 = q\\
a_3 = a_2-a_1\\
a_4 = -a_1\\
a_5 = -a_2\\
a_6 = a_1-a_2
\end{cases}
$$
$$
a_7 = a_1,\quad a_8 = a_2
$$

由数学归纳法：
$$
a_k=a_{k+6},\ a_{k+1}=a_{k+7} \implies a_{k+2}=a_{k+8}
$$
$$
\forall\ i\in\mathbb{N}^*,\quad a_{i+6} = a_i
$$

记 $r = (i-1) \bmod 6$，序列 $\{b_i\}_{i=1}^n$，目标函数：
$$
\mathcal{F}(p,q) = \sum_{i=1}^n \big|a_i(p,q) - b_i\big|
$$
$$
\min_{p,q\in \mathbb{Z}} \mathcal{F}(p,q)
$$

令 $d=p$，构造集合：
$$
\begin{align*}
X &= \{\,x\,\mid \big|d-x\,\big|\,\}\\
Y &= \{\,y\,\mid \big|q-y\,\big|\,\}\\
Z &= \{\,z\,\mid \big|q-(d+z)\big|\,\}
\end{align*}
$$

$$
\mathcal{F}(d,q) = S_X(d) + S_Y(d,q)
$$
$$
S_X(d) = \sum_{x\in X}|d-x|,\quad
S_Y(d,q) = \sum_{y\in Y}|q-y| + \sum_{z\in Z}|q-(d+z)|
$$

$$
\forall\ d_0\in\mathbb{Z},\quad
\min_q \mathcal{F}(d_0,q) = S_X(d_0) + \min_q S_Y(d_0,q)
$$
$$
F(d) = S_X(d) + \min_q S_Y(d,q)
$$
$$
\min_{d\in \mathbb{Z}} F(d)
$$

设有序序列 $\{c_k\}_{k=1}^m,\ c_1\le c_2\le\dots\le c_m$，定义：
$$
g(t) = \sum_{k=1}^m |t - c_k|
$$

令 $Z_d = \{d+z\mid z\in Z\}$，则：
$$
S_Y(d,q) = \sum_{y\in Y}|q-y| + \sum_{t\in Z_d}|q-t|
$$

记 $|Y|=q_y,\ |Z|=q_z,\ M=q_y+q_z$：
$$
k = \left\lfloor \frac{M+1}{2} \right\rfloor
$$

设有序数组 $A,B$，$|A|=n,\ |B|=m$，求解合并后第 $k$ 小元素。

前缀和定义：
$$
pre[0] = 0,\quad pre[t] = \sum_{i=1}^t A_i
$$

设 $pos = \min\{\,t\mid A_t \ge v\,\}$：
$$
\sum_{i=1}^m |v-A_i|
= \sum_{i=1}^{pos-1} (v-A_i) + \sum_{i=pos}^m (A_i-v)
$$
$$
\sum_{i=1}^{pos-1} (v-A_i) = v\cdot (pos-1) - pre[pos-1]
$$
$$
\sum_{i=pos}^m (A_i-v) = \big(pre[m]-pre[pos-1]\big) - v\cdot (m-pos+1)
$$
$$
\sum_{i=1}^m |v-A_i|
= v\cdot(pos-1) - pre[pos-1] + pre[m]-pre[pos-1] - v\cdot(m-pos+1)
$$

$F(d)$ 为凸函数，$\exists\ d^*$ 满足：
$$
\begin{cases}
d < d^* \implies F(d) \searrow\\
d > d^* \implies F(d) \nearrow
\end{cases}
$$

对区间 $[L,R]$，取
$$
m_1 = L+\dfrac{R-L}{3},\quad m_2 = R-\dfrac{R-L}{3}
$$
$$
\begin{cases}
F(m_1) < F(m_2) \implies R \leftarrow m_2\\
F(m_1) \ge F(m_2) \implies L \leftarrow m_1
\end{cases}
$$

时间复杂度：$O(n\log n)$
:::

:::info[AC code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define fst ios::sync_with_stdio(false) ; cin.tie(0) ; cout.tie(0) ;
using namespace std ;
typedef pair<int , int> PII ;
const int N = 4e6 + 7 ;
const int MOD = 998244353 ;
const int INF = 0X3F3F3F3F ;
const int dx[] = {-1 , 1 , 0 , 0} ;
const int dy[] = {0 , 0 , -1 , 1} ;

int n ; // 数列长度

int b[N] ; // 原数组 B

int x[N] , y[N] , z[N] ; // 三个分组：x存只与d相关，y存只与q相关，z存与q-d相关

int p , q , r ; // 分别表示x,y,z数组的实际长度

int u[N] , v[N] , w[N] ; // 分别表示x,y,z的前缀和数组

// 在两个有序数组中找出合并后第k小的数
// a: 第一个有序数组，na: a的长度
// c: 第二个有序数组，nc: c的长度
// d: 偏移量，实际第二个数组的值是c[j] + d
// k: 要找的第k小（1-indexed）
int kth (int* a , int na , int* c , int nc , int d , int k)
{
    // 如果a数组为空，直接从c数组取第k个，加上偏移d
    if (na == 0)
    {
        return c[k - 1] + d ;
    }
    // 如果c数组为空，直接从a数组取第k个
    if (nc == 0)
    {
        return a[k - 1] ;
    }
    // 让a数组作为长度较小的那个，减少二分次数
    if (na <= nc)
    {
        // lo: 从a中至少取多少个，hi: 从a中至多取多少个
        int lo = max (0LL , k - nc) , hi = min (na , k) ;
        while (lo < hi)
        {
            int i = lo + (hi - lo) / 2 ; // 从a中取i个元素
            int j = k - i ; // 从c中取j个元素
            // 如果a[i] < c[j-1]+d，说明a取少了，需要增大i
            if (i < na && j > 0 && a[i] < c[j - 1] + d)
            {
                lo = i + 1 ;
            }
            // 如果c[j]+d < a[i-1]，说明a取多了，需要减小i
            else if (i > 0 && j < nc && c[j] + d < a[i - 1])
            {
                hi = i ;
            }
            else
            {
                lo = i ; // 找到合法划分
                break ;
            }
        }
        int i = lo , j = k - i ; // 最终取i个从a，j个从c
        if (i == 0) // 全从c取
        {
            return c[j - 1] + d ;
        }
        if (j == 0) // 全从a取
        {
            return a[i - 1] ;
        }
        // 第k小是a[i-1]和c[j-1]+d中的较大者
        return max (a[i - 1] , c[j - 1] + d) ;
    }
    else // nc < na，对称处理，让c作为长度较小的数组
    {
        int lo = max (0LL , k - na) , hi = min (nc , k) ;
        while (lo < hi)
        {
            int j = lo + (hi - lo) / 2 ; // 从c中取j个元素
            int i = k - j ; // 从a中取i个元素
            if (j < nc && i > 0 && c[j] + d < a[i - 1])
            {
                lo = j + 1 ;
            }
            else if (j > 0 && i < na && a[i] < c[j - 1] + d)
            {
                hi = j ;
            }
            else
            {
                lo = j ;
                break ;
            }
        }
        int j = lo , i = k - j ;
        if (j == 0)
        {
            return a[i - 1] ;
        }
        if (i == 0)
        {
            return c[j - 1] + d ;
        }
        return max (a[i - 1] , c[j - 1] + d) ;
    }
}

// 计算有序数组a中所有元素到d的绝对值之和
// a: 有序数组，s: 前缀和数组，sz: 数组长度，d: 目标值

int cst (int* a , int* s , int sz , int d)
{
    if (sz == 0) // 空数组，和为0
    {
        return 0 ;
    }
    // 二分找到第一个 >= d 的位置
    int pos = lower_bound (a , a + sz , d) - a ;
    // 左半部分：对于所有a[i] < d，贡献为 d - a[i]，总和 = pos*d - 左半部分和
    int l = (int)pos * d - s[pos] ;
    // 右半部分：对于所有a[i] >= d，贡献为 a[i] - d，总和 = 右半部分和 - (sz-pos)*d
    int r = (s[sz] - s[pos]) - (int)(sz - pos) * d ;
    return l + r ; // 返回总代价
}

// 给定d，计算最小总代价
int F (int d)
{
    // 第一部分：只与d相关的代价（来自x数组）
    int s = cst (x , u , p , d) ;
    // 特殊情况：没有y也没有z
    if (q == 0 && r == 0)
    {
        return s ;
    }
    // 特殊情况：只有z数组（没有y）
    if (q == 0)
    {
        int k = (r + 1) / 2 ; // 中位数位置
        int o = d + z[k - 1] ; // 最优q = d + z的中位数
        s += cst (z , w , r , o - d) ; // 加上z部分的代价
        return s ;
    }
    // 特殊情况：只有y数组（没有z）
    if (r == 0)
    {
        int k = (q + 1) / 2 ; // 中位数位置
        int o = y[k - 1] ; // 最优q = y的中位数
        s += cst (y , v , q , o) ; // 加上y部分的代价
        return s ;
    }
    // 一般情况：同时有y和z
    int t = q + r ; // 总元素个数
    int k = (t + 1) / 2 ; // 中位数位置（第k小）
    int o = kth (y , q , z , r , d , k) ; // 找到合并后的中位数
    s += cst (y , v , q , o) ; // 加上y部分的代价
    s += cst (z , w , r , o - d) ; // 加上z部分的代价（注意要减去d）
    return s ;
}

signed main ()
{
    fst ;
    cin >> n ; // 读入数列长度
    for (int i = 0 ; i < n ; ++ i)
    {
        cin >> b[i] ; // 读入原数组B
    }
    p = q = r = 0 ; // 初始化三个数组长度为0
    // 根据下标模6的规律，将b[i]分配到x、y、z数组中
    for (int i = 0 ; i < n ; ++ i)
    {
        int t = (i + 1) % 6 ; // 计算1-indexed下标模6的值
        if (t == 1) // a1 = p，对应 x 中的项 |p - b[i]|
        {
            x[p ++] = b[i] ;
        }
        else if (t == 4) // a4 = -p，对应 x 中的项 |-p - b[i]| = |p + b[i]|，存入 -b[i] 统一为 |p - (-b[i])|
        {
            x[p ++] = -b[i] ;
        }
        else if (t == 2) // a2 = q，对应 y 中的项 |q - b[i]|
        {
            y[q ++] = b[i] ;
        }
        else if (t == 5) // a5 = -q，对应 y 中的项 |-q - b[i]| = |q + b[i]|，存入 -b[i]
        {
            y[q ++] = -b[i] ;
        }
        else if (t == 3) // a3 = q-p，对应 z 中的项 |q-p - b[i]| = |q - (p + b[i])|
        {
            z[r ++] = b[i] ;
        }
        else if (t == 0) // a6 = p-q，对应 z 中的项 |p-q - b[i]| = |q - (p - b[i])|，存入 -b[i]
        {
            z[r ++] = -b[i] ;
        }
    }
    // 对三个数组分别排序，以便后续二分查找
    sort (x , x + p) ;
    sort (y , y + q) ;
    sort (z , z + r) ;
    // 计算x的前缀和
    u[0] = 0 ;
    for (int i = 0 ; i < p ; ++ i)
    {
        u[i + 1] = u[i] + x[i] ;
    }
    // 计算y的前缀和
    v[0] = 0 ;
    for (int i = 0 ; i < q ; ++ i)
    {
        v[i + 1] = v[i] + y[i] ;
    }
    // 计算z的前缀和
    w[0] = 0 ;
    for (int i = 0 ; i < r ; ++ i)
    {
        w[i + 1] = w[i] + z[i] ;
    }
    // 三分查找最优的d，d的范围根据b_i的范围(-1e9~1e9)和n(3e5)估算为±4e9
    int L = -4'000'000'000LL ; // 左边界
    int R =  4'000'000'000LL ; // 右边界
    while (R - L > 3) // 当区间长度大于3时继续三分
    {
        int m1 = L + (R - L) / 3 ; // 第一个三等分点
        int m2 = R - (R - L) / 3 ; // 第二个三等分点
        if (F (m1) < F (m2)) // 如果左点更小，极小值在左区间
        {
            R = m2 ; // 缩小右边界
        }
        else // 如果右点更小，极小值在右区间
        {
            L = m1 ; // 缩小左边界
        }
    }
    // 最后区间长度<=3，暴力枚举所有整数取最小值
    int bs = 9e18 ; // 初始化为一个很大的数
    for (int i = L ; i <= R ; ++ i)
    {
        bs = min (bs , F (i)) ; // 更新最小值
    }
    cout << bs ; // 输出答案
    return 0 ;
}
```
:::
