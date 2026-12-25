### 观前提示

- 细心读题

- 膜拜 [Alex_Wei](https://www.luogu.com.cn/user/123294)。

## 贪心策略

显然，我们要先找到本题的操作策略。

观看样例解释，你会发现：

- 合并了 $1$、$2$ 变为 $3$。
- 合并出 $6$，拆开成两个 $3$。

即合成出倍数后直接拆。

于是令 $S_n$ 表前 $n$ 个数之和。

$$
ans = \sum_{q | S_r - S_{l-1}}(r - l) + (\frac{S_r - S_{l-1}}{q} - 1)
$$

然后你会发现，$l$、$r$ 是变值，不好做（就算是 $i = 1 \rightarrow n$ 这样的都比他好，$l$、$r$ 根本无法确定），要把它往定值上引导。

哪些是定值？$n$ 与 $S$。

于是我们可以找到一个关于 $n$ 的朴素策略：合并再拆解。

$$
ans = (n-1) + (\frac{S_n}{q} - 1)
$$

于是，我们可以利用类似反悔的思想，我们在出现上述情况时反悔，不把数加入。

这样可以减少两步：加入在拆出。
$$
ans = (n-1) + (\frac{S_n}{q} - 1) - 2\sum_{i=1}^{n-1}[q|S_i]
$$
朴素处理的速度很慢，是 $O(QN)$ 的。而要加速和式计算，就要从贡献的角度入手。

## 优化和式计算

考虑一个 $S$ 有多少贡献。（为什么不考虑 $q$ 应该很明显了吧，考虑它显然也没有优化啊，该算的还是得算）

$S$ 对所有其因数有贡献。

但是 $S \leq 10^{18}$，我们难以对所有 $S$ 对其所有因子给贡献。

但是，我们还有一个隐藏条件：$q | S_n$。（这就是写题时把所有自己能找到的条件写出来的好处）
$$
\because q|S_i,q|S_n
$$
$$
\therefore q | \gcd(S_i,S_n)
$$
也即所有 $S$ 的贡献都在 $S_n$ 的超立方体内，所以只需做一次高维后缀和即可。

## 实现细节

### 质因数分解

- 对于一个数 $n$，其次大质因子不超过 $\sqrt{n}$。

我们试除法分解到 $10^6$，如果剩下的数小于等于 $10^{12}$，则是一个质数，质因数分解完毕。

否则暴力即可。

因为此时 $S_n$ 有至少两个大于 $10^6$ 的质因子（$\frac{10^{18}}{(10^6)^2} \leq 10^6$，它必然已被整除）。

所以它们最多组出 $4$ 个数。

所以 $\sigma_0(S_n) \leq 4 \times \max\{\sigma_{0}(i\leq10^6)\}$。

使用如下代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int getd(int x)
{
    int ans = 1;
    for(int i=2;i<=sqrt(x);i++)
    {
        int cur = 0;
        while(x % i == 0)
        {
            cur++;
            x/=i;
        }
        ans *= cur+1;
    }
    return ans;
}
signed main()
{
    int ans = 0;
    for(int i=2;i<=1e6;i++)
    {
        ans = max(ans,getd(i));
    }
    cout<<ans;
}
```

结果为 `192`。

所以需要处理的 $q$ 仅有至多 `768` 个。

所以暴力完全没有问题。

### 数值、点值的互相转化

高维的单位值设为低维的极值加一即可。

```cpp
int fpow(int a,int b)
{
    int r=1;
    while(b)
    {
        if(b&1)r=r*a;
        a=a*a;
        b>>=1;
    }
    return r;
}
//uc表分解质因数后的指数
int ntp(int *uc)//把数字转化为坐标
{
    int r=0;
    for(int i=1;i<=cnt;i++)
    {
        r += uc[i] * w[i];
    }
    return r;
}
int ptn(int x)//反过来
{
    int r = 1;
    for(int i=1;i<=cnt;i++)
    {
        int cnum = x / w[i] % (c[i] + 1);
        r *= fpow(pri[i],cnum);
    }
    return r;
}
```

```cpp
w[cnt]=1;
for(int i=cnt-1;i>=0;i--)
{
    w[i] = w[i+1] * (c[i+1] + 1);
}
```

### 高维前缀和

dfs 状态，然后转移。

```cpp
void presum(int wd,int ch)//高维前缀和,wd:维度,ch：正在转移的维度
{
    if(wd > cnt)
    {
        int x = ntp(p);
        f[x - w[ch]] += f[x];
        return;
    }
    for(int i = c[wd];i>=(wd == ch);i--)
    {
        p[wd] = i;
        presum(wd+1,ch);
    }
}
```

## 完整代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,a[200005];
int pri[200005],cnt,c[200005],w[200005];
map<int,int> mp,f;
int fpow(int a,int b)
{
    int r=1;
    while(b)
    {
        if(b&1)r=r*a;
        a=a*a;
        b>>=1;
    }
    return r;
}
int ntp(int *uc)//把数字转化为坐标
{
    int r=0;
    for(int i=1;i<=cnt;i++)
    {
        r += uc[i] * w[i];
    }
    return r;
}
int ptn(int x)//反过来
{
    int r = 1;
    for(int i=1;i<=cnt;i++)
    {
        int cnum = x / w[i] % (c[i] + 1);
        r *= fpow(pri[i],cnum);
    }
    return r;
}
int p[200005];
void presum(int wd,int ch)//高维前缀和
{
    if(wd > cnt)
    {
        int x = ntp(p);
        f[x - w[ch]] += f[x];
        return;
    }
    for(int i = c[wd];i>=(wd == ch);i--)
    {
        p[wd] = i;
        presum(wd+1,ch);
    }
}
void init()
{
    //从这开始质因数分解S_n
    int maxn = a[n];
    for(int i=2;i<=1e6;i++)
    {
        if(maxn % i == 0)
        {
            pri[++cnt] = i;
            while(maxn % i == 0)
            {
                c[cnt]++;
                maxn/=i;
            }
        }
    }
    if(maxn <= 1e12 && maxn > 1)
    {
        pri[++cnt] = maxn;
        c[cnt]++;
    }
    else if(maxn != 1)return;
    //计算维度单位
    w[cnt]=1;
    for(int i=cnt-1;i>=0;i--)
    {
        w[i] = w[i+1] * (c[i+1] + 1);
    }
    //记录点gcd(S_i,S_n)
    for(int i=1;i<n;i++)
    {
        int tmp = a[i];
        for(int j=1;j<=cnt;j++)
        {
            int cur=0;
            while(tmp % pri[j] == 0)
            {
                cur++;
                tmp/=pri[j];
            }
            p[j] = min(cur,c[j]);
        }
        f[ntp(p)]++;
    }
    //逐维高维前缀和
    for(int i=1;i<=cnt;i++)
    {
        presum(1,i);
    }
    //枚举点与记录ans
    for(int i=0;i<w[0];i++)
    {
        mp[ptn(i)] = (n - 1) + (a[n] / ptn(i) - 1) - 2 * f[i];
    }
}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i],a[i] += a[i-1];
    init();
    cin>>q;
    while(q--)
    {
        int qq;
        cin>>qq;
        if(a[n] % qq)cout<<-1<<endl;
        else
        {
            if(!mp[qq])
            {
                int r = 0;
                for(int i=1;i<n;i++)
                {
                    if(a[i] % qq == 0)r++;
                }
                mp[qq] = (n-1) + (a[n] / qq - 1) - 2 * r;
            }
            cout<<mp[qq]<<endl;
        }
    }
    return 0;
}
```
