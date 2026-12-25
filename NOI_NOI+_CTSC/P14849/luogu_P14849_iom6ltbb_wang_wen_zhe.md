## 题意

题目给形式化了，懒得写了。

## 做法

我们先令四元组 $(a,b,c,d)$ 中，$a<b<c<d$，当 $a,b,c$ 确定时，当且仅当 $d=\lfloor\frac{X}{abc}\rfloor>c$ 时满足要求，证明省略。可以做到 $O(X^{\frac{3}{4}})$，显然是不行的。

我们只枚举 $a,b$，令 $K=\lfloor\frac{X}{ab}\rfloor$，可得到 $c(c+1)\le K$，可以解得 $c$ 的最大值。

接下来我们分类讨论哪两个数之和要在 $[L,R]$（为了方便表示，我们令 $R\gets R-1$）。

- $(a,b)$

  &#x20;当 $a+b\in[L,R]$ 时，贡献即为 $c_{\max}-c_{\min}+1$。

- $(a,c)$

  &#x20;易知 $c\in[L-a,R-a]$，与 $[c_{\min},c_{\max}]$ 取交即可。

- $(b,c)$

  &#x20;同上理。

- $(a,d)$

  $\lfloor\frac{K}{c}\rfloor\in[L-a,R-a]$。

  $\lfloor\frac{K}{c}\rfloor\ge L-a$，则 $c\le\frac{K}{L-a}$。

  $\lfloor\frac{K}{c}\rfloor\le R-a$，则 $c\ge\frac{K}{R-a+1}$。

  所以 $c\in[\frac{K}{R-a+1},\frac{K}{L-a}]$，与 $[c_{\min},c_{\max}]$ 取交即可。

- $(b,d)$

  &#x20;同上理。

- $(c,d)$

  $c+\lfloor\frac{K}{c}\rfloor\in[L,R]$。

  分别得到

  $$
  c^2-(R+1)c+(k+1)\le0\\
  c^2-Lc+k\ge0
  $$

  解不等式然后取交即可。

注意到上述提到的每个四元组内部经过交换后存在 $4$ 个合法的四元组，即最终答案乘 $4$。

由于只枚举 $a,b$，时间复杂度是 $O(\sqrt{X})$ 的，适当特判减少运算可以提升效率。

## 参考实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int mod=998244353;
int ans;
ll X,l,r;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>X>>l>>r;ans=0;r--;
    for(int a=1;(ll)a*(a+1)*(a+2)*(a+3)<=X;a++)
        for(int b=a+1;(ll)a*b*(b+1)*(b+2)<=X;b++)
        {
            ll K=X/((ll)a*b);
            ll c_min=b+1,c_max=(-1+sqrtl(1+4*K))/2;
            if(c_min>c_max) continue;
            if(a+b>=l&&a+b<=r) (ans+=4ll*(c_max-c_min+1)%mod)%=mod;
            {
                ll L=max(l-a,c_min),R=min(r-a,c_max);
                if(L<=R) (ans+=4ll*(R-L+1)%mod)%=mod;
            }
            {
                ll L=max(l-b,c_min),R=min(r-b,c_max);
                if(L<=R) (ans+=4ll*(R-L+1)%mod)%=mod;
            }
            {
                ll M1=max(1ll,l-a),M2=r-a;
                if(M1<=M2)
                {
                    ll L=max(K/(M2+1)+1,c_min),R=min(K/M1,c_max);
                    if(L<=R) (ans+=4ll*(R-L+1)%mod)%=mod;
                }
            }
            {
                ll M1=max(1ll,l-b),M2=r-b;
                if(M1<=M2)
                {
                    ll L=max(K/(M2+1)+1,c_min),R=min(K/M1,c_max);
                    if(L<=R) (ans+=4ll*(R-L+1)%mod)%=mod;
                }
            }
            {
                __int128_t D1=(__int128_t)(r+1)*(r+1)-4*(K+1);
                if(D1<0) continue;
                ll sD1_floor=sqrtl((long double)D1);
                while((__int128_t)sD1_floor*sD1_floor>D1) sD1_floor--;
                while((__int128_t)(sD1_floor+1)*(sD1_floor+1)<=D1) sD1_floor++;
                ll sD1_ceil=sD1_floor;
                if((__int128_t)sD1_ceil*sD1_ceil!=D1) sD1_ceil++;
                ll L=max((ll)(r+1-sD1_floor+1)/2,c_min),R=min((ll)(r+1+sD1_ceil)/2,c_max);
                if(L>R) continue;
                __int128_t D2=(__int128_t)l*l-4*K;
                if(D2<0||D2==0&&(l&1)==0) {(ans+=4ll*(R-L+1)%mod)%=mod;continue;}
                ll sD2_floor=sqrtl((long double)D2);
                while((__int128_t)sD2_floor*sD2_floor>D2) sD2_floor--;
                while((__int128_t)(sD2_floor+1)*(sD2_floor+1)<=D2) sD2_floor++;
                ll sD2_ceil=sD2_floor;
                if((__int128_t)sD2_ceil*sD2_ceil!=D2) sD2_ceil++;
                ll x1=(l-sD2_ceil)/2,x2=(l+sD2_floor+1)/2;
                if(x2<=R) (ans+=4ll*(R-max(L,x2)+1)%mod)%=mod;
                if(x1>=L) (ans+=4ll*(min(x1,R)-L+1)%mod)%=mod;
            }
        }
    cout<<ans<<"\n";
    return 0;
}
```
:::
