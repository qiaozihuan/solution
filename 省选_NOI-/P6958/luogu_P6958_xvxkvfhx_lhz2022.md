首先猜一个解法。我猜解法是二分答案。

然后就变成了求出 $ans\le mid$ 的个数。

开始推式子。

首先我们定义 $\Delta b=b_i-a_i,\Delta c=c_i-a_i$ 以及他们的前缀和 $sb_i,sc_i$，还有 $suma=\sum_1^n a_i$。

我们令第一块墙的起始点是 $x$，第二块是 $y$，并且 $x<y$。

1. $ans=suma+sb_{x+r-1}-sb_{x-1}+sb_{y+r-1}-sb_{y-1}\le mid$，$x+r-1\le y$。
2. $ans=suma+sb_{y+r-1}-sb_{x-1}+sc_{x+r-1}-sc_{y-1}\le mid$，$x+r-1>y$。

整理之，发现是一个二维偏序的问题，直接用你喜欢的方法维护一下就行了。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define N 200007
int n,r,k;
int a[N],b[N],c[N];
int suma;
int sb[N],sc[N];

int xx[N];
struct node{
    int xx,yy;
    bool operator<(const node &b)const{
        return xx<b.xx;
    }
}pp[N];
struct qry{
    int l,r,o;
    bool operator<(const qry &b)const{
        return o<b.o;
    }
}qq[N];
int bitc[N];
void add(int idx,int add){
    for(int i=idx;i<=n;i+=(i&-i)){
        bitc[i]+=add;
    }
}
int sum(int idx,int res=0){
    for(int i=idx;i;i-=(i&-i)){
        res+=bitc[i];
    }
    return res;
}

bool check(int mid){
    int res=0;
    int tot1=0,totx=0;
    memset(bitc,0,sizeof(bitc));
    for(int i=r;i<=n;++i){
        pp[++tot1]={mid-suma-sb[i]+sb[i-r],i};
        xx[++totx]=mid-suma-sb[i]+sb[i-r];
    }
    sort(xx+1,xx+totx+1);
    totx=unique(xx+1,xx+totx+1)-xx-1;
    for(int i=1;i<=tot1;++i){
        pp[i].xx=lower_bound(xx+1,xx+totx+1,pp[i].xx)-xx;
    }
    for(int i=n-r,j=tot1;i>=r;--i,--j){
        add(pp[j].xx,1);
        int oo=sb[i]-sb[i-r];
        int kk=lower_bound(xx+1,xx+totx+1,oo)-xx;
        res+=sum(n)-sum(kk-1);
    }

    memset(bitc,0,sizeof(bitc));
    tot1=0,totx=0;
    for(int i=r;i<=n;++i){
        pp[++tot1]={sc[i]-sb[i-r],i};
    }
    sort(pp+1,pp+tot1+1);
    int totq=0;
    for(int i=r;i<=n;++i){
        qq[++totq]={i-r+1,i-1,mid-suma-sb[i]+sc[i-r]};
    }
    sort(qq+1,qq+totq+1);
    for(int i=1,j=0;i<=totq;++i){
        while(j<tot1&&pp[j+1].xx<=qq[i].o){
            add(pp[j+1].yy,1);
            ++j;
        }
        res+=sum(qq[i].r)-sum(qq[i].l-1);
    }
    return res>=k;
}

signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>r>>k;
    for(int i=1;i<=n;++i){
        cin>>a[i];
        suma+=a[i];
    }
    for(int i=1;i<=n;++i){
        cin>>b[i];
    }
    for(int i=1;i<=n;++i){
        cin>>c[i];
    }
    for(int i=1;i<=n;++i){
        sb[i]=sb[i-1]+b[i]-a[i];
    }
    for(int i=1;i<=n;++i){
        sc[i]=sc[i-1]+c[i]-b[i];
    }
    int ll=1,rr=2000000000000ll,ans=0;
    while(ll<=rr){
        int mid=(ll+rr)>>1;
        if(check(mid)){
            ans=mid;
            rr=mid-1;
        }
        else{
            ll=mid+1;
        }
    }
    cout<<ans<<'\n';
}
```
:::
