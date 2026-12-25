场切了，竟然有紫？

这个东西直接推显然是困难的，考虑打表。首先发现所有 $n$ 为偶数都是无解的，可以直接判掉，证明这个是简单的。而 $n$ 为奇数时，我们观察几个情况：

$n=5, m=13$：`1 1 3 13 3`

$n=5, m=20$：`4 4 12 20 12`

$n=7,m=27$：`1 1 3 5 27 5 3`

观察到方案就是不断迭代 $m\leftarrow 2^{\left\lceil\log_2 m\right\rceil}-m$，记跳跃次数为 $step$，如果这样迭代会跳出去，即 $2\times step>n$ 则不行，再观察一下，记最后稳定到的 $m=2^t$，则如果要让最终的乘积是 $2^{2t^{\prime}+1}$ 形式等价于 $t$ 为偶数，因此简单判一下即可。分析一下，注意到这样迭代每次得到的 $m^\prime<\frac{m}{2}$，因此迭代次数是 $O(\log m)$ 级别的，时间复杂度为 $O(T\log m)$。

证明不太会，但是这样的策略显然是最优的，并且可以证明满足条件的一定合法。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back
#define SZ(vec) ((int)vec.size())

using namespace std;

typedef long long ll;
typedef pair<int,int> PII;
#define fir first
#define sec second
template<class T>void Max(T &x,T y) { if (y>x) x=y; }
template<class T>void Min(T &x,T y) { if (y<x) x=y; }

bool check(ll x)
{
    int t=__lg(x);
    if ((1ll<<t)!=x) return false;
    if (!(t&1)) return false;
    return true;
}

ll find(ll x)
{
    int t=__lg(x)+((1ll<<__lg(x))<x);
    return (1ll<<t);
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    
    int T; cin >> T;
    while (T--)
    {
        int n; ll m;
        cin >> n >> m;
        if (!(n&1)) cout << "NO\n";
        else
        {
            int step=0;
            while (find(m)!=m)
            {
                m=find(m)-m;
                step++;
            }
            if (2*step<=n) 
            {
                int t=__lg(m);
                if (!(t&1)) cout << "YES\n";
                else cout << "NO\n";
            }
            else cout << "NO\n";
        }
    }
    
    return 0;
}
```
:::
