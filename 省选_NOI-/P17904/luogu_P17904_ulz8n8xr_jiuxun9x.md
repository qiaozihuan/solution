感觉题是好题，但是开到 $3\times 10^7$ 也太不是人类了。

我们枚举一天的风力 $\displaystyle x$，统计有多少面墙不会倒塌。也就是求有多少个 $\displaystyle 1\le k\le n$，使得所有 $\displaystyle \binom{k}{i}$（$\displaystyle 1\le i\le k$）都与 $\displaystyle x$ 互质。当 $\displaystyle x=1$ 时，显然所有墙都不会倒塌，直接贡献 $\displaystyle n$。

对于 $\displaystyle x > 1$，整行组合数与 $\displaystyle x$ 互质，等价于对 $\displaystyle x$ 的每一个质因子 $\displaystyle p$，整行组合数都不被 $\displaystyle p$ 整除。先考虑仅有一个质因子 $\displaystyle p$ 的情况：对于固定的质数 $\displaystyle p$，所有 $\displaystyle 1 \le i \le k$ 均满足 $\displaystyle p \nmid \binom{k}{i}$，当且仅当 $\displaystyle k + 1$ 可以表示为：
$$
k + 1 = a p^e \quad (1 \le a < p, \, e \ge 0, \, k \ge 1)
$$

::::info[结论证明]

将 $\displaystyle k$ 与 $\displaystyle i$ 写成 $\displaystyle p$ 进制形式：$\displaystyle k = \sum_{j=0}^e d_j p^j$（其中最高位 $\displaystyle d_e \in [1, p-1]$），以及 $\displaystyle i = \sum_{j=0}^e i_j p^j$。根据 [卢卡斯定理（Lucas' Theorem）](https://arxiv.org/abs/1409.3820)，有：
$$
\binom{k}{i} \equiv \prod_{j=0}^e \binom{d_j}{i_j} \pmod p
$$
其中若 $\displaystyle i_j > d_j$ 则 $\displaystyle \binom{d_j}{i_j} = 0$。

整行组合数都不被 $\displaystyle p$ 整除，等价于 $\displaystyle k$ 在 $\displaystyle p$ 进制下低于最高位的数位全部为 $\displaystyle p - 1$。若该数位特征成立，任取 $\displaystyle 1 \le i \le k$，由 $\displaystyle i \le k$ 必有最高位 $\displaystyle i_e \le d_e$，而所有低位显然满足 $\displaystyle i_j \le p - 1 = d_j$；此时每个小组合数 $\displaystyle \binom{d_j}{i_j}$ 涉及的阶乘参数均严格小于 $\displaystyle p$，不包含因子 $\displaystyle p$，因此模 $\displaystyle p$ 均非零，乘积自然非零。反之，若存在某个低位 $\displaystyle d_t < p - 1$（$\displaystyle t < e$），取 $\displaystyle i = (d_t + 1) p^t \le p \cdot p^t \le p^e \le d_e p^e \le k$，则 $\displaystyle 1 \le i \le k$ 合法，但 $\displaystyle i$ 的第 $\displaystyle t$ 位大于 $\displaystyle d_t$，导致小组合数为零，整行出现被 $\displaystyle p$ 整除的项。

于是有 $\displaystyle k = d_e p^e + \sum_{j=0}^{e-1}(p-1)p^j = (d_e + 1)p^e - 1$。将两边加 $\displaystyle 1$ 得 $\displaystyle k + 1 = (d_e + 1)p^e$。当 $\displaystyle d_e + 1 = p$ 时，系数达到 $\displaystyle p$，直接向高位进位并入幂次写作 $\displaystyle 1 \cdot p^{e+1}$，因此必能写成 $\displaystyle a p^e$（$\displaystyle 1 \le a < p, e \ge 0$）的形式。反过来，当 $\displaystyle a \ge 2$ 时，$\displaystyle k = (a-1)p^e + (p^e - 1)$ 的最高位为 $\displaystyle a-1$，低 $\displaystyle e$ 位全为 $\displaystyle p-1$；当 $\displaystyle a = 1, e \ge 1$ 时，$\displaystyle k = p^e - 1$ 的所有数位全为 $\displaystyle p-1$。而 $\displaystyle a = 1, e = 0$ 对应 $\displaystyle k = 0$，因题目要求 $\displaystyle k \ge 1$ 予以排除。至此充要性得证。

::::

接下来考虑 $\displaystyle x$ 有多个不同质因子的情况。设最小的两个不同质因子为 $\displaystyle p<q$。由上面的结论，合法的 $\displaystyle k$ 必须满足 $\displaystyle k+1=ap^e$，其中 $\displaystyle 1\le a<p$。因为 $\displaystyle a<p<q$，所以 $\displaystyle q$ 不可能整除 $\displaystyle k+1$。另一方面，对于质因子 $\displaystyle q$，又要满足 $\displaystyle k+1=bq^f$，其中 $\displaystyle 1\le b<q$。于是只能有 $\displaystyle f=0$，也就是 $\displaystyle k+1<q$。

反过来，如果 $\displaystyle k+1<q$，那么 $\displaystyle k<q$，这一行组合数都不会含有不小于 $\displaystyle q$ 的质因子。因此，只要满足最小质因子 $\displaystyle p$ 的条件，再加上 $\displaystyle k+1<q$，其余质因子的条件就都满足了。若只有一个质因子，就把 $\displaystyle q$ 看成无穷大。

令 $\displaystyle m=\min(n+1,q)$。当 $\displaystyle q$ 存在时，$\displaystyle ap^e$ 不可能等于质数 $\displaystyle q$：$\displaystyle e=0$ 时有 $\displaystyle a<p<q$，而 $\displaystyle e\ge1$ 时有 $\displaystyle p\mid ap^e$。所以这里把 $\displaystyle k+1<q$ 放宽为 $\displaystyle k+1\le q$，并不会多算。若 $\displaystyle q$ 不存在，则直接取 $\displaystyle m=n+1$。

因此，我们只需要求出有多少个 $\displaystyle 2\le ap^e\le m$，其中 $\displaystyle 1\le a<p$。由于系数 $\displaystyle a$ 不含因子 $\displaystyle p$，每个数的这种表示都是唯一的。

设最高幂次为 $\displaystyle e = \lfloor \log_p m \rfloor$，以及该幂次下的最高系数 $\displaystyle a = \lfloor m / p^e \rfloor$。由于 $\displaystyle p^e \le m < p^{e+1}$，必然有 $\displaystyle 1 \le a < p$。对于每个较低的幂次 $\displaystyle 0 \le j < e$，系数可以取遍 $\displaystyle 1, 2, \dots, p - 1$，这 $\displaystyle e$ 个幂次共计贡献 $\displaystyle (p - 1)e$ 个数；对于最高幂次 $\displaystyle j = e$，系数可以取 $\displaystyle 1, 2, \dots, a$，贡献 $\displaystyle a$ 个数。最后减去数 $\displaystyle 1$ 对应的 $\displaystyle k=0$，当天的贡献就是

$$
(p-1)e+a-1.
$$

但是如果这样子做，我们会一直被卡最后那几个测试点。我们注意到，大部分偶数的最小素数因子都是 $2$，因此**特别处理 $\displaystyle p=2$。** 此时系数 $\displaystyle a$ 只能取 $\displaystyle 1$，合法墙号就是 $\displaystyle 1,3,7,15,\dots$。我们只需要数有多少个不超过 $\displaystyle m$ 的 $\displaystyle 2$ 的正整数次幂，贡献直接变成

$$
\lfloor\log_2 m\rfloor.
$$

用 `63-__builtin_clzll(m)` 就能直接求出这个值，不必再循环求幂次。所有偶数天都会遇到 $\displaystyle p=2$，所以这个特判可以省掉很多次连乘。对于其他的 $\displaystyle p$，再通过连乘求出最高幂次即可。

先用线性筛预处理最小质因子。枚举每一天，取出最小质因子 $\displaystyle p$，把它的幂次全部除去，剩余部分的最小质因子就是 $\displaystyle q$，再按上面的公式累加贡献即可。

设筛的上界为 $\displaystyle U\approx3\times10^7$，枚举天数为 $\displaystyle D=r-l+1$。计入除质因子和求幂的开销，总时间复杂度的一个上界为 $\displaystyle O\bigl(U+D(\log(r+1)+\log(n+1))\bigr)$，空间复杂度为 $\displaystyle O(U)$。

## 代码

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define ll long long
#define ld long double
const int maxn=3e7+10;
#define rep(i,x,y)  for(int i=(x);i<(y);i++)
#define YES cout<<"YES"<<'\n';return;
#define NO cout<<"NO"<<'\n';return;
#define Yes cout<<"Yes"<<'\n';return;
#define No cout<<"No"<<'\n';return;
#define fi first
#define se second
#define eb emplace_back
#define pb push_back
#define all(a)  a.begin(),a.end()
using namespace std;
bool is_prime[maxn];int prime[maxn],p1[maxn],p2[maxn];
int cnt=0;
const int inf=2e9;
void init(){
    for(int i=0;i<maxn;i++){
        p1[i]=i;
    }
    p1[1]=inf;
    memset(is_prime,1,sizeof(is_prime));
    is_prime[0]=0;
    is_prime[1]=0;
    int cnt=0;
    for(int i=2;i<maxn;i++){
        if(is_prime[i]){
            prime[cnt++]=i;
        }
        for(int j=0;j<cnt&&1ll*i*prime[j]<maxn;j++){
            int nxt=i*prime[j];
            is_prime[nxt]=0;
            int p=prime[j];
            p1[nxt]=min(p,p1[nxt]);
            // if(p<p1[nxt]){
            //     p2[nxt]=p1[nxt];
            //     p1[nxt]=p;
            // }
            if(i%prime[j]==0){
                break;
            }
            // else{
                
            // }
        }
    }
}
void solve(){   
    int n,l,r;cin>>n>>l>>r;
    ll ans=0;
    for(int i=l;i<=r;i++){
        if(i==1){
            ans+=(ll)n;
            continue;
        }
        int p=p1[i];
        int ii=i;
        while(ii%p==0){
            ii/=p;
        }
        int q=p1[ii];
        int m=min(n+1,q);
        if(p==2){
            ans+=63-__builtin_clzll(m);
            continue;
        }
        int e=0;
        ll k=1;
        int mm=m;
        while(mm>=k){
            k*=(ll)p;
            e+=1;
        }
        k/=p;
        e-=1;
        int a=m/k;
        ans+=1ll*(p-1)*e+a-1;
    }
    cout<<ans;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    int T=1;
    //cin>>T;
    init();
    while(T--){
        solve();
    }
    return 0;
}
```
