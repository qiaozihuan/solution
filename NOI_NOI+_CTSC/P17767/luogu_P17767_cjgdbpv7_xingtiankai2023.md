思路参考了 deepseek。  
本文期望询问次数为 $n + O(\log n)$。
# 思路
显然两个排列等价，当且仅当它们所有点对的距离相等，故要么所有的 $b_i = a_i$，要么所有的 $b_i = n + 1 - a_i$。  
设 $D(i,j) = |a_i - a_j|$。  
## 处理初始下标
考虑将初始排列打乱，然后选取三个坐标 $1,2,3$，令
$$
\begin{aligned}
A&=\operatorname{query}(1,2,3)=D(1,2)+D(2,3)\\
B&=\operatorname{query}(2,1,3)=D(1,2)+D(1,3)\\
C&=\operatorname{query}(1,3,2)=D(1,3)+D(2,3)
\end{aligned}
$$
则
$$D(1,2) = \frac{A + B - C}{2},D(2,3) = \frac{A+C-B}{2},D(1,3)=\frac{B+C-A}{2}$$。  
令 $c_1 = 0,c_2 = D(1,2)$。  
则第三个点可能在 $c_1$ 的左侧或右侧，即
$$c_3=
\begin{cases}
-D(1,3),&D(2,3)=D(1,2)+D(1,3)\\
+D(1,3),&\text{otherwise}
\end{cases}
$$
这样得到的 $c$ 最后做一个平移就可以变成 $a$。
## 处理剩余下标
维护当前已经处理过的点中：
- 坐标最小值位置 `mn`，记其坐标为 $L$；
- 坐标最大值位置 `mx`，记其坐标为 $U$；
- 极差 $R = U - L$；

对于一个新的下标 $i$，记 $d = D(i,mn) = \operatorname{query}(i,mn,mx) - R$。
### 情况 1：$d = R$
此时 $c_i$ 只能是 $L - d$。
### 情况 2：$d\ge n - R$
因为当前区间 $[L,L+R]$ 内已经有 $R + 1$ 个坐标值，故区间外只有 $n - R - 1$ 个坐标值，故 $c_i$ 只能是 $L + d$。
### 情况 3：剩余的情况
记 $d_2 = D(i,mx) = \operatorname{query}(mn,i,mx) - d$。  
* 若 $R + d = d_2$，则 $c_i = L - d$。
* 否则，$c_i = L + d$。
# 询问次数分析
- 初始三个点：$3$ 次询问；
- 剩下 $n - 3$ 个点：每个至少 $1$ 次询问；
- 只有情况 $3$ 需要额外一次询问。

把剩余下标随机打乱后再处理。可以证明，额外询问次数的期望为 $O(\log n)$。
直观上：
- 成为新的最小值或最大值只会在“记录”处发生，随机排列的期望记录数是调和级数 $O(\log n)$；
- 非记录点需要第二次询问时，它必须落在当前最小值附近长度约为 $n-R$ 的范围内。

已经处理 $t$ 个点时，区间外坐标数的期望是$\frac{2(n-t)}{t+1}$，因此这一步触发额外询问的概率期望是 $O(1/(t+1))$，对 $t$ 求和得到 $O(\log n)$。所以总询问次数期望为$n+O(\log n)$。
# 代码
```
// 思路参考deepseek
#include<iostream>
#include<vector>
#include<algorithm>
#include<random>
using namespace std;
#ifdef _WIN32
    #define getchar _getchar_nolock
#else
    #define getchar getchar_unlocked
#endif
int read() {
    int x=0,f=1;char chr=getchar();
    while (chr<'0'||'9'<chr){if(chr=='-')f=-f;chr=getchar();}
    while ('0'<=chr&&chr<='9'){x=x*10+chr-'0';chr=getchar();}
    return x*f;
}
const int N = 8e4 + 10;
int query(int i,int j,int k);
int p[N];
random_device rd;
mt19937 gen(rd());
vector<int> solve(int n,int sid) {
    vector<int> ans(n,-1);
    for (int i = 1; i <= n; i++) p[i] = i;
    shuffle(p + 1,p + n + 1,gen);
    int A = query(p[1],p[2],p[3]),B = query(p[2],p[1],p[3]),C = query(p[1],p[3],p[2]);
    int d12 = (A + B - C) / 2,d23 = (A + C - B) / 2,d13 = (B + C - A) / 2;
    ans[p[1] - 1] = 0;
    ans[p[2] - 1] = d12;
    if (d23 == d12 + d13) {
        ans[p[3] - 1] = -d13;
    }
    else {
        ans[p[3] - 1] = d13;
    }
    int mn = p[1],mx = p[1];
    for (int i = 2; i <= 3; i++) {
        if (ans[p[i] - 1] < ans[mn - 1]) mn = p[i];
        if (ans[p[i] - 1] > ans[mx - 1]) mx = p[i];
    }
    for (int i = 4; i <= n; i++) {
        int R = ans[mx - 1] - ans[mn - 1];
        int d = query(p[i],mn,mx) - R;
        if (d == R) {
            ans[p[i] - 1] = ans[mn - 1] - d;
            mn = p[i];
        }
        else if (d >= n - R) {
            ans[p[i] - 1] = ans[mn - 1] + d;
            if (d > R) mx = p[i];
        }
        else {
            int d2 = query(mn,p[i],mx) - d;
            if (R + d == d2) {
                ans[p[i] - 1] = ans[mn - 1] - d;
                mn = p[i];
            }
            else {
                ans[p[i] - 1] = ans[mn - 1] + d;
                if (d > R) mx = p[i];
            }
        }
    }
    mn = 0;
    for (int i = 0; i < n; i++) mn = min(mn,ans[i]);
    for (int i = 0; i < n; i++) ans[i] = ans[i] - mn + 1;
    return ans;
}
```
