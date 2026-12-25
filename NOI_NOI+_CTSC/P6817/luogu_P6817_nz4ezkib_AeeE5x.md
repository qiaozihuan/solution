## 前言

↑这个人写题解写一半把自己电脑电源碰掉了。

## Solution

考虑取 $m=2$，则显然能发现答案的下界为 $\lceil\frac{n}{2}\rceil$。

考虑随机取一个位置，则这个位置恰好在最终答案集合的概率大于一半。

钦定位置 $k$ 一定位于最终集合中，记 $b_i=|a_i-a_k|$，则在模 $m$ 意义下 $i$ 和 $k$ 在同一集合中的条件是 $m\mid b_i$。

考虑对所有的 $b_i$ 分解质因数，对每个质因子计数，找出现次数最多的那个。

然后为了让 $m$ 尽可能大，我们取所有包含这个质因子的 $b_i$ 的 $\gcd $ 作为答案的 $m$ 即可。

别忘了算上 $b_i=0$ 的数量。

暴力分解质因数很可能会爆炸，一种可能的方案是提前筛出每个数的其中任意一个质因子，能压缩枚举质因子的时间。

## Code

随机取个 $20$ 次，错误率大概是 $(\frac{1}{2})^{20}=0.000001$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

mt19937 mtg((unsigned int)chrono::high_resolution_clock().now().time_since_epoch().count());
long long f(long long l,long long r){return mtg()%(r-l+1)+l;}

int maxfac[10000010];
bool isprime[10000010];
vector<int> primes;

void sieve(int n){
    for(int i=2;i<=n;i++) isprime[i]=true;
    for(int i=2;i<=n;i++){
        if(isprime[i]) primes.push_back(i);
        for(int p:primes){
            if(i*p>n) break;
            isprime[i*p]=false;
            if(i%p==0) break;
        }
    }
    for(int x:primes) for(int i=1;i*x<=n;i++) maxfac[i*x]=x;
}

int n;
int a[100010],b[100010];

int main(){
    // cin.tie(0)->sync_with_stdio(false);

    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    sieve(a[max_element(a+1,a+1+n)-a]);

    pair<int,int> ans={0,0};
    for(int t=1;t<=20;t++){
        int pos=f(1,n);
        for(int i=1;i<=n;i++) b[i]=abs(a[i]-a[pos]);

        map<int,int> mp;
        for(int i=1;i<=n;i++){
            int x=b[i];
            while(x>1){
                int p=maxfac[x];mp[p]++;
                while(x%p==0) x/=p;
            }
        }

        int cntmax=0,resm=0;
        for(auto [x,y]:mp) cntmax=max(cntmax,y);
        for(auto [x,y]:mp) if(y==cntmax){ 
            int vgcd=0;
            for(int i=1;i<=n;i++) if(b[i]%x==0) vgcd=__gcd(vgcd,b[i]);
            resm=max(resm,vgcd);
        }
        ans=max(ans,{cntmax+count(b+1,b+1+n,0),resm});
    }
    cout<<ans.first<<" "<<ans.second<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
