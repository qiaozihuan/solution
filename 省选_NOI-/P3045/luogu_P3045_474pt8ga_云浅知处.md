首先我们判掉 $K$ 张优惠券用不完的情况，即最小的 $K$ 个 $C_i$ 之和大于 $M$ 的情况，这种情况一定是选 $C_i$ 最小的若干头奶牛。下面我们的讨论都假设优惠券会用完。

我们考虑，如果确定了要买哪些奶牛，最小代价是多少：就是它们的 $P_i$ 之和，减去前 $K$ 大的 $P_i-C_i$。

于是我们考虑按照 $P_i-C_i$ 排序，则最优方案一定形如一个前缀里面选 $K$ 个用 $C_i$ 的价钱买下（一定是 $C$ 最小的 $K$ 个），后缀里面在价钱不超过 $M$ 的情况下，尽可能用 $P_i$ 的价钱买下更多的奶牛。

使用数据结构维护一下即可，时间复杂度 $O(N\log N)$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second

using namespace std;

#define gc getchar
inline ll read(){
    ll x=0,f=1;char c=getchar();
    for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
    for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
    return x*f;
}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=1e5+5;
int n,k;ll M;
struct Node{int P,C;}val[N];
bool used[N];

signed main(void){

#ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
#endif

    n=read(),k=read(),M=read();
    for(int i=1;i<=n;i++)val[i].P=read(),val[i].C=read();

    sort(val+1,val+n+1,[&](const Node &A,const Node &B){return A.P-A.C>B.P-B.C;});
    multiset<int>S,T1,T2;

    ll sum=0,sumR=0;
    for(int i=1;i<=k;i++)sum+=val[i].C,S.insert(val[i].C);
    for(int i=k+1;i<=n;i++)T2.insert(val[i].P);
    while(T2.size()&&M-sum>=sumR+*T2.begin()){
        T1.insert(*T2.begin()),sumR+=*T2.begin(),T2.erase(T2.begin());
    }

    int ans=0;if(sum<=M)cmax(ans,k+(int)(T1.size()));
    for(int i=k+1;i<=n;i++){
        if(val[i].C<*--S.end()){
            sum-=*--S.end(),S.erase(--S.end());
            S.insert(val[i].C),sum+=val[i].C;
        }
        if(T2.find(val[i].P)!=T2.end())T2.erase(T2.find(val[i].P));
        else sumR-=val[i].P,T1.erase(T1.find(val[i].P));
        while(T2.size()&&M-sum>=sumR+*T2.begin()){
            T1.insert(*T2.begin()),sumR+=*T2.begin(),T2.erase(T2.begin());
        }
        if(sum<=M)cmax(ans,k+(int)(T1.size()));
    }

    if(sum>M){
        assert(ans==0);
        while(*S.begin()<=M)M-=*S.begin(),ans++,S.erase(S.begin());
    }
    cout<<ans<<endl;

    return 0;
}
```
