### [链接](https://www.luogu.com.cn/problem/P6406)

#### SHABER！

一个地方没取模调了 $1.5$ 个小时 ！！！

可以维护两个双指针，$\operatorname{p_1}$ 和 $\operatorname{p_2}$，把右区间分成 $3$ 部分，而我们要做的是，在右半部分维护一些东西，然后从 $\operatorname{mid}$ 往左扫一遍，能够 $O(1)$ 算出某一点为左端点，以右区间所有点为右端点的总贡献。

- 第一部分：左边贡献最大值和最小值；
	
    答案为：
    
    $$\begin{aligned}ans &= \sum_{i = \operatorname{mid} + 1} ^ {\operatorname{p_1}} \left(\operatorname{Len} + i -\operatorname{mid} \right) L_{\max}L_{\min}\\
    &= \operatorname{Len}\left(\operatorname{p_1} - \operatorname{mid} \right)\operatorname{Mul} + \dfrac{\operatorname{p_1}(\operatorname{p_1} + 1)}{2} \operatorname{Mul}
    \end{aligned}$$
	
    注意，$\dfrac{\operatorname{p_1}(\operatorname{p_1} + 1)}{2} \operatorname{Mul}$ 需要取模！！！

    这一部分是平凡的。  

- 第三部分：最大值最小值均在右边贡献；

    答案为：

    $$\begin{aligned}ans &= \sum_{i = \operatorname{p_2} + 1} ^ {\operatorname{r}} \left(\operatorname{Len} + i -\operatorname{mid} \right) R_{\max}R_{\min}\\
    &= \operatorname{Len}\left[\sum_{}R_{\max} R_{\min} \right] + \left[ \sum_{} i'R_{\max} R_{\min} \right]
    \end{aligned}$$

- 第二部分：左右各贡献一个：

    - 最大值在右：

    $$\begin{aligned}ans &= 

    \sum_{i = \operatorname{p_1} + 1} ^ {\operatorname{p_2}} \left(\operatorname{Len} + i -\operatorname{mid} \right) R_{\max}L_{\min}\\
    &= \operatorname{Len}L_{\min}\left[\sum_{} R_{\min} \right] + L_{\min} \left[ \sum_{} i'R_{\max} \right]

    \end{aligned}$$

    - 最大值在左：

    $$\begin{aligned}ans &= 

    \sum_{i = \operatorname{p_1} + 1} ^ {\operatorname{p_2}} \left(\operatorname{Len} + i -\operatorname{mid} \right) L_{\max}R_{\min}\\
    &= \operatorname{Len}R_{\min}\left[\sum_{} L_{\min} \right] + R_{\min} \left[ \sum_{} i'L_{\max} \right]

    \end{aligned}$$

其中，这六个括起来的东西是一定要维护的。  
（注释：$i' = i - mid$）

然后就能 $O(1)$ 的计算了。

总时间复杂度 $O\left(n \log n \right)$。

这玩意细节还是很多的，但是多码几遍就行了；  
我就码了 $45$ 分钟就基本码完了，就是那个地方没有取模；

具体细节见代码；

```cpp
#include <bits/stdc++.h>
#define _ 500520

using namespace std;

namespace RE{

const long long Mod = 1e9;

template<typename T>
inline void read(T &x) {
    x = 0;
    char c(getchar());
    bool f(true);
    for (; !isdigit(c); c = getchar())
        if (c == '-') f = false;
    for (; isdigit(c); c = getchar())
        x = (x << 3) + (x << 1) + (c ^ 48);
    return x *= f ? 1 : -1, void();
}

template<typename T1, typename T2, typename T3 = long long>
inline T1 vadd(T1 x, T2 y, T3 mod = Mod) {
    T1 tmp = x + y;
    return tmp >= mod ? tmp - mod : tmp;
}

template<typename T1, typename T2, typename T3 = long long>
inline void cadd(T1 &x, T2 y, T3 mod = Mod) {
    return x = vadd(x, y, mod), void();
}

template<typename T1, typename T2, typename T3 = long long>
inline T1 vmul(T1 x, T2 y, T3 mod = Mod) {
    T3 tmp = 1ll * x * y;
    return tmp < mod ? tmp : tmp - tmp / mod * mod;
}

template<typename T1, typename T2>
inline void cmul(T1 &x, T2 y) {
    x = vmul(x, y);
}

}
using namespace RE;

int n, ans;

int a[_];

int Mn[_], Mx[_];// 可有可无
int sMn[_], sMx[_];
int isMn[_], isMx[_];
int smul[_], ismul[_];

void CDQ(int l, int r) {
    if (l == r)
        return cadd(ans, vmul(a[l], a[r])), void();

    const int mid = (l + r) >> 1;
    
    CDQ(l, mid); CDQ(mid + 1, r);

    for (register int i = mid; i <= r; ++i)
        Mn[i] = Mx[i] = sMn[i] = sMx[i] = isMx[i] = isMn[i] = smul[i] = ismul[i] = 0;

    Mn[mid] = Mod, Mx[mid] = -Mod;

    for (register int i = mid + 1; i <= r; ++i) {
        Mn[i] = min(Mn[i - 1], a[i]);
        Mx[i] = max(Mx[i - 1], a[i]);
        sMn[i] = vadd(sMn[i - 1], Mn[i]);
        sMx[i] = vadd(sMx[i - 1], Mx[i]);
        isMx[i] = vadd(isMx[i - 1], vmul(i - mid, Mx[i]));
        isMn[i] = vadd(isMn[i - 1], vmul(i - mid, Mn[i]));
        smul[i] = vadd(smul[i - 1], vmul(Mx[i], Mn[i]));
        ismul[i] = vadd(ismul[i - 1], vmul(i - mid, vmul(Mx[i], Mn[i])));
    }

    int p1 = mid, p2 = mid;
    int Max = -1e9, Min = 1e9, Mul;

    for (register int i = mid ; i >= l; --i) {

        int Last = ans;
        Max = max(Max, a[i]);
        Min = min(Min, a[i]);
        Mul = vmul(Max, Min);
        while (Mx[p1 + 1] < Max && Mn[p1 + 1] > Min && p1 < r) ++p1;
        while ((Mx[p2 + 1] < Max || Mn[p2 + 1] > Min) && p2 < r) ++p2; 
        int L = mid - i + 1;

        cadd(ans, vmul(vmul(p1 - mid, L), Mul));
        cadd(ans, vmul((1ll * (p1 - mid) * (p1 - mid + 1)) / 2 % Mod, Mul));//取模！！！！！！！！！！！！！！！！！！！

        cadd(ans, vmul(L, vadd(smul[r], Mod - smul[p2])));
        cadd(ans, vadd(ismul[r], Mod - ismul[p2]));

        if(Max > Mx[p1 + 1]) {
            cadd(ans, vmul(L, vmul(Max, vadd(sMn[p2], Mod - sMn[p1]))));
            cadd(ans, vmul(Max, vadd(isMn[p2], Mod - isMn[p1])));
        }

        else {
            cadd(ans, vmul(L, vmul(Min, vadd(sMx[p2], Mod - sMx[p1]))));
            cadd(ans, vmul(Min, vadd(isMx[p2], Mod - isMx[p1])));
        }

    }
}

main() {

    read(n);

    for (register int i = 1; i <= n; ++i) {
        read(a[i]);
    }

    CDQ(1, n);

    cout << ans << endl;

}
```
