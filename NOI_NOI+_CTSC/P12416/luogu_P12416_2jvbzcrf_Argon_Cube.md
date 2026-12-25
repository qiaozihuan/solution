简单题。

----

看到 $a$ 递增显然要将 $a$ 做差分并将 $b$ 做后缀和消去这个条件。现在我们要解决的问题变成了：

> 对于所有满足 $\sum_{i=1}^nia_i=m$ 的数列 $a$ 求 $\sum_{i}a_ib_i$ 之和。

显然我们会用生成函数去尝试描述这个东西。首先拆 $b_i$ 的贡献，枚举 $a_i=j$，经过简单的推导得到答案是

$$\sum_ib_i\sum_jj[x^{m-ij}](1-x^i)F(x)$$

其中

$$F(x)=\prod_{i=1}^{\color{red}n}\frac{1}{1-x^i}$$

这个东西和分拆数只差了一个上标 $m\to n$，那我们直接算出分拆数 $\prod_{i=1}^{\color{red}m}(1-x^i)^{-1}$ 然后再把 $(1-x^i)(n<i\leq m)$ 乘回来就行了。

算出 $F(x)$ 后暴力就是 $\Theta(m\log n)$。时间复杂度 $\Theta(m\sqrt m+(m-n)^2+m\log n)$。

```cpp
int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    dp[0]=1;
    int n,m;
    cin>>n>>m;
    fori(i,1,n)
        cin>>va[i];
    reverse(rgo1(va,n));
    fori(i,1,m)
    {
        for(int j=1,k;(k=j*(j*3-1)/2)<=i;j++)
            dp[i]+=(j&1?dp[i-k]:p-dp[i-k]);
        for(int j=-1,k;(k=j*(j*3-1)/2)<=i;j--)
            dp[i]+=(-j&1?dp[i-k]:p-dp[i-k]);
        dp[i]%=p;
    }
    fori(i,n+1,m)
        ford(j,m,i)
            (dp[j]+=p-dp[j-i])%=p;
    long long ans=0;
    fori(i,1,n)
    {
        va[i]+=va[i-1];
        long long a=0;
        for(int j=0;j*i<=m;j++)
            a+=j*(dp[m-j*i]-(m>=(j+1)*i?dp[m-j*i-i]:0)+p)%p;
        ans+=va[i]%p*(a%p)%p;
    }
    cout<<ans%p;
    return 0;
}
```
