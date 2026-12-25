# 题目链接

[P4091 [HEOI2016/TJOI2016] 求和](https://www.luogu.com.cn/problem/P4091)

# 解题思路 & 参考代码

前置知识：第二类斯特林数的通项公式 $\displaystyle\begin{Bmatrix}n\\m\end{Bmatrix} = \sum_{i=0}^{m} (-1)^{i} \times \frac{1}{i!(m-i)!}\times (m-i)^n$。

考虑在组合意义下解释一下这个式子，先考虑这么一个问题，有 $n$ 个球，$m$ 种颜色，每个球都要染成 $m$ 种颜色中的一个，每种颜色都要被使用至少一次，求方案数。

显然这个式子答案为 $\begin{Bmatrix}n\\m\end{Bmatrix} m!$。

考虑换一个角度去做这个问题，考虑容斥，钦定有 $i$ 个颜色不被选取，则答案为：

$$\sum_{i=0}^{m} (-1)^i \binom{m}{i} (m-i)^n$$

由于这个式子和 $\begin{Bmatrix}n\\m\end{Bmatrix} m!$ 是相等的，因此有：

$$
\begin{aligned}
\begin{Bmatrix}n\\m\end{Bmatrix} =& \frac{1}{m!} \sum_{i=0}^{m} (-1)^i \binom{m}{i} (m-i)^n\\

=& \frac{1}{m!} \sum_{i=0}^{m} (-1)^i \frac{m!}{i!(m-i)!} (m-i)^n\\

=& \sum_{i=0}^{m} (-1)^i \frac{1}{i!(m-i)!} (m-i)^n\\
\end{aligned}
$$

---

考虑推一下式子：

$$
\begin{aligned}
&\sum_{i=0}^n\sum_{j=0}^i \begin{Bmatrix}i\\j\end{Bmatrix}\times 2^j \times j!\\
=& \sum_{i=0}^n\sum_{j=0}^n \begin{Bmatrix}i\\j\end{Bmatrix}\times 2^j \times j!\\
=& \sum_{j=0}^n 2^j \times j! \sum_{i=0}^n \begin{Bmatrix}i\\j\end{Bmatrix}\\
=& \sum_{j=0}^n 2^j \times j! \sum_{i=0}^n \sum_{k=0}^{j} (-1)^k \frac{1}{k!(j-k)!} (j-k)^i\\
=& \sum_{j=0}^n 2^j \times j! \sum_{k=0}^{j}  \frac{(-1)^k}{k!(j-k)!} \sum_{i=0}^n (j-k)^i \\
=& \sum_{j=0}^n 2^j \times j! \sum_{k=0}^{j}  \frac{(-1)^k}{k!} \sum_{i=0}^n \frac{(j-k)^i}{(j-k)!} \\
\end{aligned}
$$

容易发现 $\displaystyle\sum_{k=0}^{j}  \frac{(-1)^k}{k!} \sum_{i=0}^n \frac{(j-k)^i}{(j-k)!}$ 这个式子的前半部分都与 $k$ 有关，后半部分都与 $(j-k)$ 有关，故考虑设两个多项式 $f,g$：

$$
f(x) = \frac{(-1)^x}{x!}\\
g(x) = \sum_{i=0}^{n} \frac{x^i}{x!} =  \frac{\sum_{i=0}^{n} x^i}{x!} = \frac{\frac{x^{n+1}-1}{x-1}}{x!} = \frac{x^{n+1}-1}{(x-1)x!}
$$

那么原式子即为 $\displaystyle\sum_{j=0}^n 2^j \times j! [x^j](f \ast g)$，NTT 一下即可，时间复杂度为 $O(n \log n)$。

:::info[参考代码]
```cpp
ll n,m;
ll f[3000010],g[3000010];
ll tree[3000010];
void NTT(ll n,ll*f,bool opt)
{
    forl(i,0,n-1)
        if(i<tree[i])
            swap(f[i],f[tree[i]]);
    for(ll Pw=2;Pw<=n;Pw<<=1)
    {
        ll len=Pw>>1,
        tG=pw(opt?G:invG,(mod-1)/Pw,mod);
        forll(k,0,n-1,Pw)
        {
            ll num=1;
            forl(l,k,k+len-1)
            {
                ll now=num*f[len+l]%mod;
                f[len+l]=f[l]-now;
                if(f[len+l]<0)
                    f[len+l]+=mod;
                f[l]+=now;
                if(f[l]>mod)
                    f[l]-=mod;
                num=num*tG%mod;
            }
        }
    }
}
vector<ll>Solve(ll n,ll m,ll*f,ll*g)
{
    n++,m++;
    m+=n,n=1;
    while(n<m)
        n*=2;
    forl(i,0,n-1)
        tree[i]=(tree[i>>1]>>1)|((i&1)?n>>1:0);
    NTT(n,f,1),NTT(n,g,1);
    forl(i,0,n-1)
        f[i]=f[i]*g[i]%mod;
    NTT(n,f,0);
    ll invn=pw(n,mod-2,mod);
    vector<ll>v;
    forl(i,0,m-2)
        v.pb(f[i]*invn%mod);
    return v;
}
void solve()
{
    cin>>n;
    forl(i,0,n)
    {
        if(i%2==0)
            f[i]=inv[i];
        else
            f[i]=mod-inv[i];
    }
    g[0]=1,g[1]=n+1;
    forl(i,2,n)
        g[i]=((pw(i,n+1,mod)-1)*pw(i-1,mod-2,mod)%mod*inv[i]%mod+mod)%mod;
    vector<ll>v=Solve(n,n,f,g);
    ll ans=0;
    forl(i,0,n)
        add(ans,pw(2,i,mod)*fac[i]%mod*v[i]%mod);
    cout<<ans<<endl;
}
```
:::
