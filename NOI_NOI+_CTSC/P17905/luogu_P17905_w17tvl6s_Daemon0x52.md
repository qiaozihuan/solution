# 题解：P17905 白沙的水族馆（multi version）

## 简要题意

第 $k$ 面墙有 $k$ 排，第 $i$ 排有 $\binom{k}{i}$ 种玻璃。风力 $x$ 能吹倒一排 $y$ 种玻璃当且仅当$\gcd(x,y)>1$。一面墙只要有一排被吹倒就整面倒。

对 $n$ 面墙，求 $\sum_{x=l}^{r} f(x)$，其中 $f(x)=$ 第 $x$ 天**不被吹倒**的墙数。

## 思路

### 引理：Kummer 定理

$p\mid \binom{k}{i}$ 当且仅当 $k-i$ 与 $i$ 在 $p$ 进制下相加有进位。由此可得：

$$
p \nmid \binom{k}{i}\ \ (\forall i\in[0,k])\iff k+1=d\cdot p^{t},\ d\in[1,p-1],\ t\ge 0
$$

（即 $k$ 的 $p$ 进制表示中，除最高位外全是 $p-1$。）

因此**墙 $k$ 不被 $x$ 吹倒**$\iff$ 对 $x$ 的每个质因子 $p$，都有 $k+1=d_p\cdot p^{t_p}$（$d_p\in[1,p-1]$）。

设 $m=k+1$，$x$ 的质因子 $p_1<p_2<\dots$。若 $x$ 有两个不同质因子，对 $p_1$ 的要求 $m=d_1p_1^{t_1}$ 意味着 $m$ 去掉 $p_1$ 因子后 $\le p_1-1$，即 $m$ 的所有非 $p_1$ 质因子都 $<p_1$；但 $p_2$ 也是 $x$ 的质因子且 $p_2>p_1$，若 $p_2\mid m$ 则矛盾。所以：

> 墙 $k$ 不被 $x$ 吹倒 $\iff m=k+1$ 满足 $m=d\,p_1^{t}$（$d\in[1,p_1-1],t\ge0$），且 $m\le p_2-1$（若 $x$ 有次小质因子 $p_2$）。

于是：

$$
f(x)=\big\{m\in[2,n+1]: m=d\cdot \mathrm{lp}[x]^{t},\ d\in[1,\mathrm{lp}[x]-1],\ t\ge0,\ m\le \mathrm{sp}[x]-1\big\}
$$

其中 $\mathrm{lp}[x],\mathrm{sp}[x]$ 是 $x$ 的最小、次小质因子（无次小时$\mathrm{sp}=\infty$）。令

$$
cnt_p(N)=\big\{m\in[2,N]:m=d\,p^{t},d\in[1,p-1],t\ge0\big\}
$$

则 $f(x)=cnt_{\mathrm{lp}[x]}\big(\min(n+1,\ \mathrm{sp}[x]-1)\big)$。

$cnt_p(N)$关于 $N$ 的增量发生在 $N+1=d\,p^{t}$ 处。把 $f(x)$ 关于 $n$ 的增量事件离线：

- **count 部分**：对每个 $x$，枚举 $m=d\cdot\mathrm{lp}[x]^{t}$（$t\ge1$，$d\in[1,p-1]$，$m\le\mathrm{sp}[x]-1$ 或 $\le n_{\max}+2$），在 $n'=m-2$ 处给位置 $x$ 一个 $+1$ 事件。总事件数约 $7\times10^5$。
- 按 $n$ 扫描，树状数组维护每个 $x$ 当前的 $cnt$ 值，查询时区间求和。

**$cnt_p$ 的 $t=0$ 项**（$m\in[2,p-1]$）等价于 $\min(n,\mathrm{lp}[x]-2)$，单独算：

$$
\sum_{x\in[l,r]}\min(n,\mathrm{lp}[x]-2)
=\sum_{x\in[l,r]}\big(\mathrm{lp}[x]-2\big)-\sum_{x\in[l,r]}\max\big(0,\mathrm{lp}[x]-(n+2)\big)
$$

第一项前缀和 $O(1)$；第二项枚举 $p\le316$ 的质数（用「最小质因子 $>m$ 的个数」表差分求 $\{x:\mathrm{lp}[x]=p\}$），$p>316$ 用质数前缀和，$O(1)$。

复杂度 $\mathcal O(N\log N+T)$。

## Code

```cpp
int main()
{
    IOS;
    for(int i=2;i<=N-5;i++) if(!lp[i])
        for(int j=i;j<=N-5;j+=i) if(!lp[j]) lp[j]=i;
    for(int x=2;x<=N-5;x++)
    {
        int t=x,f=lp[x];
        while(t%f==0) t/=f;
        if(t>1) sp[x]=lp[t];
    }
    for(int i=2;i<=N-5;i++)
        if(lp[i]==i)
            prm[++pc]=i;
    for(int i=1;i<=pc;i++)
        pi[prm[i]]=1,ps[prm[i]]=prm[i];
    for(int i=1;i<=N-5;i++)
        pi[i]+=pi[i-1],ps[i]+=ps[i-1];
    for(int i=2;i<=N-5;i++)
        pre[i]=pre[i-1]+(long long)(lp[i]-2);
    for(int m=1;m<B;m++)
    {
        int cur=0;
        for(int y=1;y<=N-5;y++)
        {
            if(y==1||lp[y]>m) cur++;
            num[m][y]=cur;
        }
    }
    for(int x=2;x<=N-5;x++)
    {
        int p=lp[x];
        int U=sp[x]?sp[x]-1:N-3;
        for(long long pp=p;pp<=U;pp*=p)
            for(int d=1;d<p;d++)
            {
                long long m=(long long)d*pp;
                if(m>U) break;
                int np=(int)m-2;
                if(np>=0) Add(np,x);
            }
    }
    int T;
    cin>>T;
    for(int i=1;i<=T;i++)
    {
        int n;
        cin>>n>>ql[i]>>qr[i];
        Add_Query(n,i);
    }
    for(int n=1;n<=N-5;n++)
    {
        for(int e=head[n-1];e;e=nxt[e]) Modify(to[e],1);
        for(int e=qhead[n];e;e=qnxt[e])
        {
            int id=qto[e],l=ql[id],r=qr[id];
            long long res=Sum(r)-Sum(l-1);
            long long p1=pre[r]-pre[l-1];
            int K=n+2;
            long long corr=0;
            for(int i=1;i<=pc&&prm[i]<=B;i++)
            {
                int p=prm[i];
                if(p<=K) continue;
                int cnt=(num[p-1][r]-num[p-1][l-1])-(num[p][r]-num[p][l-1]);
                if(cnt) corr+=(long long)(p-K)*cnt;
            }
            int lo=max(l,max(K,B)+1);
            if(lo<=r) corr+=(ps[r]-ps[lo-1])-(long long)K*(pi[r]-pi[lo-1]);
            p1-=corr;
            res+=p1;
            if(l<=1&&1<=r) res+=n;
            ans[id]=res;
        }
    }
    for(int i=1;i<=T;i++)
        cout<<ans[i]<<'\n';
    return 0;
}
```

我喜欢你呀
