参考了 @yyyyxh 的题解。

# 题目链接

[P10681 [COTS 2024] 奇偶矩阵 Tablica](https://www.luogu.com.cn/problem/P10681)

# 解题思路

下文分析复杂度时设 $n,m$ 同阶。

考虑直接暴力枚举 $n$ 行中有 $a$ 行 $1$，$b$ 行 $2$。$m$ 列中有 $c$ 行 $1$，$d$ 行 $2$。

此时天然满足 $a + b = n$，$c + d = m$，$a + 2b = c + 2d$，那么我们只需要枚举 $a$ 即可解方程得到 $b,c,d$ 的值，枚举量是 $O(n)$ 的。

接下来我们考虑怎么计数。

考虑组合意义，有 $m$ 种球，其中 $c$ 种球只有一个，$d$ 种球有两个，现在我们需要将这些球划分成 $n$ 个大小不超过 $2$ 的非空集合序列，满足同一个集合中的球的颜色互不相同。

我们首先考虑 $c+2d$ 个球排成序列的方案数，为 $\displaystyle\frac{(c+2d)!}{2^d}$，然后我们按顺序依次分配给每个集合，此时会有两种情况会多计数：

- 出现形如 $\{1,1\}$ 状物的集合。
- 在同一个集合中放 $\{1,2\}$，$\{2,1\}$ 应当算作同一种方案。

第一种情况我们直接容斥一下就行，第二种情况在处理完第一种情况后直接将答案乘上 $2^{-b}$ 即可。

于是我们钦定有 $x$ 个集合一定被分配到了相等的数，然后进行容斥，答案即为：

$$\sum_{a+b=n,c+d=m,a+2b=c+2d}^{}\binom{n}{a}\binom{m}{c}\sum_{x=0}^{\min(b,d)} (-1)^x \binom{b}{x}\binom{d}{x}x!\frac{(c+2d-2x)!}{2^{d+b-x}}$$

时间复杂度 $O(n^2)$。

:::info[参考代码]
```cpp
ll n,m,ans;
ll inv2[1000010];
void solve()
{
    cin>>n>>m;
    forl(a,0,n)
    {
        ll b=n-a,d=a+b*2-m,c=m-d;
        ll S=0;
        forl(x,0,min(b,d))
        {
            if(x%2)
                add(S,-C(b,x)*C(d,x)%mod*fac[x]%mod*fac[c+(d-x)*2]%mod*inv2[d+b-x]);
            else
                add(S,C(b,x)*C(d,x)%mod*fac[x]%mod*fac[c+(d-x)*2]%mod*inv2[d+b-x]);
        }
        S=S*C(n,a)%mod*C(m,c)%mod;
        add(ans,S);
    }
    cout<<ans<<endl;
}
```
:::
