垂死病中惊坐起。——@[_zhangcx](/user/1651763)

防御性题解致歉。

---

对于一组括号序列字符串对 $(A,B)$，可以根据其内容画出一个点二维平面上的轨迹图。该点**走完**第 $i$ 步后所在位置为 $(x_i,y_i)$，做出如下定义：

* $(x_0,y_0) = (0,0)$
* $(x_i,y_i) = (x_{i-1} - 1 + 2[A_i = \texttt (],y_{i-1} - 1 + 2[B_i = \texttt (])$

显然该点最终一定会返回 $(0,0)$，并且，提取在两个字符串 $A,B$ 中字符相同的位置得到一个新串 $s$，其**必定合法**，且层次为：

$$
\frac{1}{2} \times \max_{i=0}^{n} (x_i+y_i)
$$

也就是说，我们如果要统计合法且对应新串 $s$ 层次**小于等于** $i$ 的括号匹配对 $(A,B)$ 的数量，其轨迹需要满足下面三个条件：

1. 任意 $x_i > -1$。
2. 任意 $y_i > -1$。
3. 任意 $x_i + y_i < (2i+2)$

也就是说，我们可以画三条线，表达式分别为 $x = -1,y=-1,x+y=2i+2$，我们需要通过容斥，求出所有从 $(0,0)$ 出发**不碰到**这三条线的轨迹数量。

这里定义函数 $P(x) = \binom{n}{\frac{n+x}{2}}$，数字 $P(x) \times P(y)$ 可以表示**没有任何限制**的情况下，从 $(0,0)$ 点出发，走 $n$ 步最终到达 $(x,y)$ 点的轨迹数。钦定 $k = 2i+2$。

推导容斥即可发现，最终答案长这样：
$$
\begin{aligned}
&\sum_{a=-\infty}^{\infty}\sum_{b=-\infty}^{\infty}P((2k+4)a)P((2k+4)b)+P((2k+4)a-2)P((2k+4)b-2)+P((2k+4)a+k)P((2k+4)b-2-k)+P((2k+4)a-2-k)P((2k+4)b+k) - P((2k+4)a-2)P((2k+4)b)-P((2k+4)a)P((2k+4)b-2)-P((2k+4)a-2-k)P((2k+4)b-2-k)-P((2k+4)a+k)P((2k+4)b+k) \\
=& (\sum_{a=-\infty}^\infty P((2k+4)a)-P((2k+4)a-2))^2 - (\sum_{a=-\infty}^\infty P((2k+4)a-2-k)-P((2k+4)a+k))^2
\end{aligned}
$$

实际上 $a,b$ 不需要从负无穷算到正无穷，其值非零的位置只有 $O(\frac{n}{i})$ 个，暴力算即可，最终复杂度 $O(n \ln n)$。

::::success[点我查看 AC 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1000010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
ll fac[N],ifac[N];const ll mod = 998244353;
ll qpow(ll base,ll e){ll res = 1;
    while(e){
        if(e & 1)res = res * base % mod;
        base = base * base % mod;
        e >>= 1;
    }return res;
}
int n;
ll binom(int x,int y){
    if(y > x || y < 0)return 0;
    return fac[x] * ifac[y] % mod * ifac[x-y] % mod;
}
ll put(int x){return binom(n,n+x>>1);}
ll last = 0;
// 主函数
int main(){
    fac[0] = 1;for(int i = 1;i < N;++i)fac[i] = fac[i-1] * i % mod;ifac[N-1] = qpow(fac[N-1],mod-2);
    for(int i = N-2;i >= 0;--i)ifac[i] = ifac[i+1] * (i+1) % mod;
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i = 1;i <= (n>>1);++i){int k = (i<<1)+2;
        ll ax = 0,bx = 0,ay = 0,by = 0;
        int tx;ll tmp;
        // 从 0 到 n
        for(int j = 0;;++j){
            bool flag = 0;
            tx = (2*k+4)*j;tmp = put(tx);if(tmp)flag = 1;
            ax = (ax+tmp)%mod,ay = (ay+tmp)%mod;
            tx = (2*k+4)*j-2;tmp = put(tx);if(tmp)flag = 1;
            ax = (ax-tmp+mod)%mod,ay = (ay-tmp+mod)%mod;
            tx = (2*k+4)*j-2-k;tmp = put(tx);if(tmp)flag = 1;
            bx = (bx+tmp)%mod,by = (by-tmp+mod)%mod;
            tx = (2*k+4)*j+k;tmp = put(tx);if(tmp)flag = 1;
            bx = (bx-tmp+mod)%mod,by = (by+tmp)%mod;
            if(!flag)break;
        }
        for(int j = -1;;--j){
            bool flag = 0;
            tx = (2*k+4)*j;tmp = put(tx);if(tmp)flag = 1;
            ax = (ax+tmp)%mod,ay = (ay+tmp)%mod;
            tx = (2*k+4)*j-2;tmp = put(tx);if(tmp)flag = 1;
            ax = (ax-tmp+mod)%mod,ay = (ay-tmp+mod)%mod;
            tx = (2*k+4)*j-2-k;tmp = put(tx);if(tmp)flag = 1;
            bx = (bx+tmp)%mod,by = (by-tmp+mod)%mod;
            tx = (2*k+4)*j+k;tmp = put(tx);if(tmp)flag = 1;
            bx = (bx-tmp+mod)%mod,by = (by+tmp)%mod;
            if(!flag)break;
        }
        ll ans = (ax*ay+bx*by) % mod;
        cout << (ans - last + mod) % mod << ' ';
        last = ans;
    }
    return 0;
}
```
::::
