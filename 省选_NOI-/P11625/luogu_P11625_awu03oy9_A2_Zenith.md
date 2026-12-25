1 min：我草这能做？

3 min：$c,d$ 是参数啊，那感觉可以差分一下变成只有 $1$ 个参数的情况。

5 min：可以算一个类似于支配点对的东西。令 $I_{l,r}$ 为 $[l,r]$ 的逆序对数。对于 $[x,y] \sube [l,r]$，如果 $I_{x,y} \le I_{l,r} \le x$，就称 $[l,r]$ 支配了 $[x,y]$。我们又发现：固定 $l$，$I_{l,r}$ 关于 $r$ 单调不降，所以对于 $l$ 一定存在一个 $p_l$ 使得 $[l,p_l]$ 支配所有满足 $l \le j \le p_l$ 的 $[l,j]$。容易发现 $p_l$ 单调不降，因为若 $p_l > p_{l+1}$，那么让 $p_{l+1} = p_l$ 一定不劣，因为 $[l,p_l]$ 可以支配 $l+1,p_{l+1}$。那么对于区间 $[l,r]$ 的询问，答案就是 $\sum\limits_{i=l}^r (\min(p_i,r)-i+1)$。这个东西显然存在 $\log$ 的做法，即利用 $p$ 的单调性二分，甚至可以利用 P8337 的做法把这个东西做到 $\mathcal{O}(1)$。然后求 $p$ 是可以通过双指针优化到 $n \log n$ 的。做完了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define lb(i) ((i)&(-(i)))
using namespace std;
const int N=5e5+7;
int n,q,c,d,x,V;
int a[N],p[N],S[N];
int l[N],r[N],Ans[N];
int t[N];
inline void Add(int x,int dt){
    for(int i=x;i<=V;i+=lb(i))t[i]+=dt;
}inline int Qry(int x){int ret=0;
    for(int i=x;i;i-=lb(i))ret+=t[i];return ret;
}int S2(int x){return x*(x+1)>>1;}
signed main(){
    #ifndef ONLINE_JUDGE
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    #endif
    cin>>n>>c>>d;
    for(int i=1;i<=n;i++)cin>>a[i],V=max(V,a[i]);
    cin>>q;
    for(int i=1;i<=q;i++)cin>>l[i]>>r[i];
    x=d;
    int cl=1,cr=0,I=0;
    while(cl<=n){
        // cout<<cl<<" "<<I<<endl;
        while(cr<n&&I+Qry(V)-Qry(a[cr+1])<=x){I+=Qry(V)-Qry(a[cr+1]),Add(a[cr+1],1);++cr;}
        p[cl]=cr;
        I-=Qry(a[cl]-1);Add(a[cl],-1);++cl;
    }
    // for(int i=1;i<=n;i++)cout<<p[i]<<" ";cout<<endl;
    for(int i=1;i<=n;i++)S[i]=S[i-1]+p[i]-i+1;
    for(int i=1;i<=q;i++){
        int L=l[i],R=r[i];
        while(L<R){
            int mid=L+R+1>>1;
            if(p[mid]<=r[i])L=mid;
            else R=mid-1;
        }if(p[L]>r[i])Ans[i]+=S2(r[i]-l[i]+1);
        else Ans[i]+=S[L]-S[l[i]-1]+S2(r[i]-L);
    }memset(t,0,sizeof(t));
    x=c-1;
    cl=1,cr=0,I=0;
    while(cl<=n){
        // cout<<cl<<" "<<I<<endl;
        while(cr<n&&I+Qry(V)-Qry(a[cr+1])<=x){I+=Qry(V)-Qry(a[cr+1]),Add(a[cr+1],1);++cr;}
        p[cl]=cr;
        I-=Qry(a[cl]-1);Add(a[cl],-1);++cl;
    }
    // for(int i=1;i<=n;i++)cout<<p[i]<<" ";cout<<endl;
    for(int i=1;i<=n;i++)S[i]=S[i-1]+p[i]-i+1;
    for(int i=1;i<=q;i++){
        int L=l[i],R=r[i];
        while(L<R){
            int mid=L+R+1>>1;
            if(p[mid]<=r[i])L=mid;
            else R=mid-1;
        }if(p[L]>r[i])Ans[i]-=S2(r[i]-l[i]+1);
        else Ans[i]-=S[L]-S[l[i]-1]+S2(r[i]-L);
    }for(int i=1;i<=q;i++)cout<<Ans[i]<<endl;return 0;
}
```
