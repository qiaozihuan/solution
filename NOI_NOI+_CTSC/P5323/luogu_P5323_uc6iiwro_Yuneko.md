# 题目链接

[P5323 [BJOI2019] 光线](https://www.luogu.com.cn/problem/P5323)

# 解题思路 & 参考代码

设 $f_i$ 为穿过第 $i$ 层玻璃时的概率，$g_i$ 为从第 $i$ 层玻璃被反射上去的概率，则有：

$$
f_i = a_if_{i-1} + b_i g_{i+1}\\

g_i = b_if_{i-1} + a_i g_{i+1}
$$

考虑到 $f_n,g_n$ 下一层的状态都是无效的，则有：

$$
f_n = a_if_{n-1}\\

g_n = b_if_{n-1}
$$

继续以此类推，考虑 $f_{n-1},g_{n-1}$ 的值：

$$
f_{n-1} = a_{n-1}f_{n-2} + b_{n-1}(b_nf_{n-1})\\

g_{n-1} = b_{n-1}f_{n-2} + a_{n-1} (b_nf_{n-1}) 
$$

设 $F_i = \displaystyle\frac{f_i}{f_{i-1}}$，$G_i = \displaystyle\frac{g_i}{f_{i-1}}$。

则有：

$$
f_i = a_if_{i-1} + b_i g_{i+1}\\

\frac{f_i}{f_{i-1}} = a_i + \frac{b_i g_{i+1}}{f_{i-1}}\\

F_i = a_i + G_{i+1} b_i F_i\\

F_i = \frac{a_i}{1 - G_{i+1} \times b_i}\\
$$

$$
g_i = b_if_{i-1} + a_i g_{i+1}\\

\frac{g_i}{f_{i-1}} = b_i + \frac{a_i g_{i+1}}{f_{i-1}}\\

G_i = b_i + G_{i+1} a_i F_i\\
$$

同理，可以依次倒序求出 $f_{n-2 \sim 1},g_{n-2 \sim 1}$ 的表示方式，最后用 $f_0 = 1$ 还原回去即可，时间复杂度 $O(n)$。

:::info[参考代码]
```cpp
ll n,iv100=pw(100,mod-2,mod),ans=1;
ll a[500010],b[500010],f[500010],g[500010];
void solve()
{
    cin>>n;
    forl(i,1,n)
        cin>>a[i]>>b[i],
        a[i]=a[i]*iv100%mod,
        b[i]=b[i]*iv100%mod;
    forr(i,n,1)
        f[i]=a[i]*pw(1-b[i]*g[i+1]%mod+mod,mod-2,mod)%mod,
        g[i]=b[i]+g[i+1]*a[i]%mod*f[i]%mod,
        ans=ans*f[i]%mod;
    cout<<ans<<endl;
}
```
:::
