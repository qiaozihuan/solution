# 题解：P2284 \[HNOI2003] 密室之门

这么老的题竟然还能交题解，~~那必须水一篇~~。

前置知识：**exGCD**，**同余方程相容性**。

## 题意

$n$ 组多测，第 $i$ 组有 $a_i$ 个环形转盘。
第 $j$ 个转盘有 $b_{i,j}$ 个格子（编号 $0\sim b_{i,j}-1$），初始指针位置为 $p_{i,j}$。
指针每固定时间（1.53 秒何意味）顺时针转一格，问是否存在时刻 $t$，让**所有转盘指针同时指向 0**。

## 思路

设满足条件的时刻为 $t$，单个转盘归 0 的条件：

$(p + t) \mod b = 0$

整理为标准同余方程：

$\boldsymbol{t \equiv -p \pmod b} \quad \Rightarrow \quad t \equiv (b-p) \pmod b$

#### 另结论：

**同余方程组有解的充要条件：任意两个方程两两相容**

因此本题无需编写完整 exCRT 合并方程，仅两两判断方程是否有解即可（数据范围爆 long long 了所以会 WA，老题独有的不给具体范围）。

## AC 代码

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 110;

int mod[N];
int rem[N];

inline void exgcd(int a, int &x, int b, int &y, int &gcd) {
    if (b == 0) {
        x = 1, y = 0, gcd = a;
        return ;
    }
    exgcd(b, y, a % b, x, gcd);
    y -= a / b * x;
}

inline bool check(int r1, int m1, int r2, int m2) {
    int x, y, gcd;
    exgcd(m1, x, m2, y, gcd);
    return (r1 - r2) % gcd == 0;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    
    int n;
    cin >> n;
    
    while (n--) {
        int a;
        cin >> a;
        
        if (a == 1) {
            int b, p;
            cin >> b >> p;
            cout << "possible\n";
            continue;
        }
		
        bool ok = 1;
        for (int i = 1, b, p; i <= a; ++i) {
            cin >> b >> p;
            mod[i] = b;
            rem[i] = (b - p) % b; 
        }
		
        for (int i = 1; i <= a && ok; ++i)
            for (int j = i + 1; j <= a && ok; ++j)
                if (!check(rem[i], mod[i], rem[j], mod[j]))
                    ok = 0;
		
        cout << (ok ? "possible\n" : "impossible\n");
    }
    
return 0;
}
```
