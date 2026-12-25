注意到 $m=2$ 的时候，把 $n$ 个数分成两堆（奇数、偶数），取大的那堆得到答案下界 $\lceil \dfrac{n}{2} \rceil$。

这就是说，我们随机一个数，有 $> \dfrac{1}{2}$ 的概率它在最终“这 $k$ 个数”之中。

那我们随机钦定一个数 $x \in S_k$（这里 $S_k$ 是答案 $k$ 个数的可重集），考虑令所有 $y \in S_k \setminus \{x\}$ 都 $y \gets |y-x|$，所有这样的 $y$ 就都变成了 $m$ 的倍数。因此，我们只需要找到一个 $m(m \ge 2)$ 使得 $m$ 的倍数尽可能多即可。

具体实现时，我们可以把 $|y-x|$ 质因数分解。枚举质数 $p \in \mathbb P$，考虑把 $p$ 的倍数取 $\gcd$ 作为 $m$，$p$ 的倍数的个数作为 $k$ 即可。

单个数质因数分解朴素实现是 $\mathcal O(\sqrt V)$ 的，但我们可以预处理 $(1,V]$ 每个数的最小质因数（线性筛），每次试除最小质因数即可，这样复杂度来到了 $\mathcal O(\max_{m \le V}\Omega(m))$。这不是我写错了，$\Omega(V)$ 表示 $V$ 的质因子（可重复）个数，它的平均阶是 $\mathcal O(\log \log V)$，最大阶是 $\mathcal O(\log V)$。

假设我们随机了 $T$ 轮，复杂度为 $\mathcal O(Tn \Omega(V) + V)$ 的，后者源于线性筛。正确性是 $1-\Big(\dfrac{n-k_{\max}}{n}\Big)^T \ge 1-\Big(\dfrac{1}{2}\Big)^T = \dfrac{2^T-1}{2^T}$ 的，取 $T=20$ 就可以。

代码实现比较玄学，随机数取的是 `rand()%n+1` 前 $3$ 个（$T=3$ 实测可以通过），随机种子留空。

随便跑到了最优解，应该很快就会~~被叉掉~~被超过。

:::success[仅供参考]
```cpp
static inline void init(int n){
    int pc=0;
    rep(i,2,n){
        if(!low[i])low[i]=i,pri[++pc]=i;
        for(int c=1;c<=pc&&i*pri[c]<=n&&pri[c]<=low[i];c++)
            low[i*pri[c]]=pri[c];
    }
}

static inline void solve(int p){
    int ans=0,T=0;
    rep(i,1,n){
        b[i]=a[i]>=a[p]?a[i]-a[p]:a[p]-a[i];
        if(!b[i]){ans++;continue;}
        int cur=b[i];
        while(cur>1){
            int L=low[cur];
            if(!cnt[L])mp[++T]=L;cnt[L]++;
            do cur/=L;while(cur%L==0);
        }
    }
    int mx=0,mc=0,v=0;
    rep(i,1,T){
        if(cnt[mp[i]]>mx){mx=cnt[mp[i]];v=0;}
        if(cnt[mp[i]]==mx)vec[++v]=mp[i];
        cnt[mp[i]]=0;
    }
    rep(i,1,v){
        int x=0;
        rep(j,1,n)if(b[j]%vec[i]==0)
            x=__gcd(x,b[j]);
        mc=max(mc,x);
    }
    mx+=ans;
    if(mx>k)k=mx,m=mc;
    else if(mx==k&&mc>m)m=mc;
}

signed main(){
    n=rd();
    int s1=不告诉你;
    int s2=不告诉你;
    int s3=不告诉你;
    rep(i,1,n)if((a[i]=rd())&1)k++;
    int b1=a[s1],b2=a[s2],b3=a[s3];
    rep(i,1,n)
        mx=max(mx,max(max(
            a[i]>b1?a[i]-b1:b1-a[i],
            a[i]>b2?a[i]-b2:b2-a[i]),
            a[i]>b3?a[i]-b3:b3-a[i]));
    init(mx);m=2,k=max(k,n-k);
    solve(s1),solve(s2),solve(s3);
    write(k),putchar(32),write(m);
}
```
:::
