回旋镖正中眉心，笔者因为没写这道题导致没写出来 CSP-S2024 T3。这篇文章讲下动态规划的设计。

发现将 $a$ 排序后，我们要将其划分为两个子序列 $X,Y$，要求邻项的异或和要满足要求。设 $f_i$ 表示第 $i$ 项属于 $X$，且 $i-1$ 属于 $Y$，类似地设 $g_i$ 表示第 $i$ 项属于 $Y$，且 $i-1$ 属于 $X$。怎么转移呢？以 $f_i$ 为例，枚举 $j<i$，钦定 $[j,i-1]$ 都属于 $Y$，此时要求这个区间内邻项异或和都不小于 $k_2$。然后检查 $a_{j-1}\operatorname{xor}a_i$ 是否不小于 $k_1$，转移即可。形式化地讲：

$$\sum_{j=1}^{i-1}[\forall k\in[j+1,i-1],a_k\operatorname{xor}a_{k-1}\ge k_2][a_{j-1}\operatorname{xor} a_i \ge k_1\vee j=1]g_j$$

使用 trie 维护转移即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int P=1e9+7;
const int N=2e5+3;
void add(int &x,int y){if((x+=y)>=P)x-=P;}
int n,cnt;
ll k1,k2;
ll a[N];
int t[N*120][2],sum[N*120];
void ins(int p,ll x,int k){
    for(int i=60;~i;--i){
        bool c=x>>i&1;
        if(!t[p][c])t[p][c]=++cnt;
        add(sum[p=t[p][c]],k);
    }
}
int ask(int p,ll x,ll k){
    int ans=0;
    for(int i=60;~i&&p;--i){
        bool c=x>>i&1;
        if(!(k>>i&1)){
            add(ans,sum[t[p][!c]]);
            p=t[p][c];
        }else p=t[p][!c];
    }
    add(ans,sum[p]);
    return ans;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>k1>>k2;
    for(int i=1;i<=n;++i)cin>>a[i];
    sort(a+1,a+1+n);cnt=2;
    for(int i=2,dA=1,dB=1;i<=n;++i){
        int tA=ask(1,a[i],k2)+dA,tB=ask(2,a[i],k1)+dB;
        if((a[i]^a[i-1])<k1)t[1][0]=t[1][1]=0,dA=0;
        if((a[i]^a[i-1])<k2)t[2][0]=t[2][1]=0,dB=0;
        ins(1,a[i-1],tB);ins(2,a[i-1],tA);
    }
    printf("%lld\n",((ll)sum[t[1][0]]+sum[t[1][1]]+sum[t[2][0]]+sum[t[2][1]])%P);
    return 0;
}
```
