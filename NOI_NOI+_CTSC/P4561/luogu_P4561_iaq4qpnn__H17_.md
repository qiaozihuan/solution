## 题目分析

首先考虑题目的弱化：给定你序列，求期望次数。

假设序列长是 $n$，数 $x$ 出现了 $cnt_x$ 次，期望次数是 $\frac{n!}{\prod\limits_{x} cnt_x!}$。

显然一共有 $n!$ 中序列，但是每个数重复了 $cnt_x!$ 次。

考虑贪心的添加元素：每次添加 $[l,r]$ 中出现次数最少的，这样除去的数最少。

出现次数最后显然是一些相同的数和几个比较大得数，可以二分这个“大众数”。

剩下的余数贪心的填给“大众数”的部分，余数一定不大于这个“大众数”数量，不然就不符合二分的结果了。

需要求逆元，数组可以用 `map` 维护，时间复杂度 $O(Tn\log n\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ALL(x) x.begin(),x.end()
using namespace std;
constexpr int N=1e7+2e5+1,p=998244353;
int T,n,m,l,r,fac[N],ans;
map<int,int>mp;
void init();
int qpow(int,int),inv(int);
map<int,int>::iterator it_,itend_;
int check(int val){
    int ret=0,cnt=0;
    auto it=it_,itend=itend_;
    for(;it!=itend;it++){
        ret+=max(val-(it->second),0ll);
        cnt++;
        if(ret>m)
            return m+1;
    }
    ret+=((r-l+1)-cnt)*val;
    if(ret>m)
        return m+1;
    else    
        return ret;
}
void Main(){
    mp.clear();
    cin>>n>>m>>l>>r;
    ans=fac[n+m];
    for(int i=1,ai;i<=n;i++){
        cin>>ai;
        mp[ai]++;
    }
    it_=mp.lower_bound(l),itend_=mp.upper_bound(r);
    for(auto[k,v]:mp)
        if(k<l||k>r)
            (ans*=inv(fac[v]))%=p;
    int ll=0,rr=10000000;
    while(ll<rr){
        int mid=(ll+rr+1)>>1;
        if(check(mid)<=m)
            ll=mid;
        else
            rr=mid-1;
    }
    m-=check(ll);
    auto it=mp.lower_bound(l),itend=mp.upper_bound(r);
    int cnt=0,cnt_=0;
    for(int val=inv(fac[ll]);it!=itend;it++){
        if(ll<(it->second))
            (ans*=inv(fac[it->second]))%=p;
        else
            (ans*=val)%=p;
        cnt_++;
    }
    (ans*=qpow(inv(fac[ll]),(r-l+1)-cnt_))%=p;
    (ans*=qpow(inv(ll+1),m))%=p;
    cout<<ans<<'\n';
    return;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    init();
    for(cin>>T;T;--T)
        Main();
    return 0;
}
void init(){
    fac[0]=1;
    for(int i=1;i<N;i++)
        fac[i]=fac[i-1]*i%p;
    return;
}
int qpow(int a,int b){
    int ret=1;
    a%=p;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
int inv(int x){
    return qpow(x,p-2);
}
```
