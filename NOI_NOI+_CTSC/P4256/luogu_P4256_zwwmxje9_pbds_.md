好题啊。

首先值域只到 $100$，而 $\pi(100)=25$，因此我们可以把 $\operatorname{lcm}$ 和 $\gcd$ 拆成质因子次数的 $\max$ 和 $\min$，用 $25$ 棵线段树维护。但是这样内存会爆掉，我们可以用 $8$ 位整数类型 `uint8_t` 维护，就不会爆内存了。这是个朴素的想法，然而常数要乘上 $25$，再加上线段树的大常数，加上一堆预处理优化也只有 $70$ 分。

:::info[$70$ 分代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    uint8_t mx,mn,tag;
}p[25][1048579];
int a[300005];
int tab[25][101];
int pw[25][10];
const int primes[25]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97};
void pushdown(int tr,int k){
    if(p[tr][k].tag==255)return;
    p[tr][k<<1].mx=p[tr][k<<1].mn=p[tr][k<<1].tag=p[tr][k].tag;
    p[tr][k<<1|1].mx=p[tr][k<<1|1].mn=p[tr][k<<1|1].tag=p[tr][k].tag;
    p[tr][k].tag=255;
}
void update(int tr,int k,int l,int r,int x,int y,int v){
    if(l>=x&&r<=y){
        p[tr][k].mx=p[tr][k].mn=p[tr][k].tag=v;
        return;
    }
    pushdown(tr,k);
    int mid=l+r>>1;
    if(x<=mid)update(tr,k<<1,l,mid,x,y,v);
    if(y>mid)update(tr,k<<1|1,mid+1,r,x,y,v);
    p[tr][k].mx=max(p[tr][k<<1].mx,p[tr][k<<1|1].mx);
    p[tr][k].mn=min(p[tr][k<<1].mn,p[tr][k<<1|1].mn);
}
uint8_t qmx(int tr,int k,int l,int r,int x,int y){
    if(l>=x&&r<=y)return p[tr][k].mx;
    pushdown(tr,k);
    int mid=l+r>>1;
    uint8_t ans=0;
    if(x<=mid)ans=max(ans,qmx(tr,k<<1,l,mid,x,y));
    if(y>mid)ans=max(ans,qmx(tr,k<<1|1,mid+1,r,x,y));
    return ans;
}
uint8_t qmn(int tr,int k,int l,int r,int x,int y){
    if(l>=x&&r<=y)return p[tr][k].mn;
    pushdown(tr,k);
    int mid=l+r>>1;
    uint8_t ans=6;
    if(x<=mid)ans=min(ans,qmn(tr,k<<1,l,mid,x,y));
    if(y>mid)ans=min(ans,qmn(tr,k<<1|1,mid+1,r,x,y));
    return ans;
}
void init(int tr,int k,int l,int r){
    p[tr][k].tag=255;
    if(l==r){
        p[tr][k].mx=p[tr][k].mn=tab[tr][a[l]];
        return;
    }
    int mid=l+r>>1;
    init(tr,k<<1,l,mid);
    init(tr,k<<1|1,mid+1,r);
    p[tr][k].mx=max(p[tr][k<<1].mx,p[tr][k<<1|1].mx);
    p[tr][k].mn=min(p[tr][k<<1].mn,p[tr][k<<1|1].mn);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    for(int i=1;i<=100;i++){
        int x=i;
        for(int j=0;j<=24;j++)while(x%primes[j]==0)x/=primes[j],tab[j][i]++;
    }
    for(int i=0;i<=24;i++){
        pw[i][0]=1;
        for(int j=1;pw[i][j-1]<=100;j++)pw[i][j]=pw[i][j-1]*primes[i];
    }
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=0;i<=24;i++)init(i,1,1,n);
    while(q--){
        char op;
        int l,r,v;
        cin>>op>>l>>r>>v;
        if(op=='L'){
            int ans=1;
            for(int i=0;i<=24;i++)ans=ans*pw[i][qmx(i,1,1,n,l,r)]%v;
            cout<<ans<<'\n';
        }
        if(op=='G'){
            int ans=1;
            for(int i=0;i<=24;i++)ans=ans*pw[i][qmn(i,1,1,n,l,r)]%v;
            cout<<ans<<'\n';
        }
        if(op=='C'){
            for(int i=0;i<=24;i++)update(i,1,1,n,l,r,tab[i][v]);
        }
        if(op=='S'){
            int ans=1;
            for(int i=0;i<=24;i++)ans=ans*(1+qmn(i,1,1,n,l,r))%v;
            cout<<ans<<'\n';
        }
    }
}
```
[submission](https://www.luogu.com.cn/record/295055076)
:::

我们发现，即使是 $2$ 的幂次也最多到 $6$，而 $8$ 位整数能够存 $0\sim255$ 的整数，因此用 $8$ 位整数存都太浪费了，能不能压位呢？能！我们发现 $2$ 的幂次最多到 $6$，有 $7$ 种可能，一共需要 $3$ 位，同理，$3$ 的幂次有 $5$ 种可能需要 $3$ 位，$5$ 的幂次有 $3$ 种可能需要 $2$ 位，$7$ 的幂次有 $3$ 种可能需要 $2$ 位，而再往上从 $11$ 开始就最多是 $1$ 次幂了（因为 $11^2$ 已经超过 $100$ 了），只需要 $1$ 位。总共需要 $3+3+2+2+1\times21=31$ 位，正好能用 `int` 存下。

于是我们可以只开一棵线段树，压位存每个质数的幂次，就可以通过了，完全不需要卡常。

:::info[$100$ 分代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    unsigned mx,mn,tag;
}p[1048579];
int a[300005];
int tab[25][101];
int pw[25][10];
const int primes[25]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97};
const int cbit[25]={3,3,2,2,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1};
unsigned gval(int x){
    unsigned ans=0,m=0;
    for(int i=0;i<=24;i++)ans|=tab[i][x]<<m,m+=cbit[i];
    return ans;
}
unsigned fmx(unsigned x,unsigned y){
    return max(x&7,y&7)+((max(x>>3&7,y>>3&7))<<3)+((max(x>>6&3,y>>6&3))<<6)+((max(x>>8&3,y>>8&3))<<8)+(((x>>10)|(y>>10))<<10);
}
unsigned fmn(unsigned x,unsigned y){
    return min(x&7,y&7)+((min(x>>3&7,y>>3&7))<<3)+((min(x>>6&3,y>>6&3))<<6)+((min(x>>8&3,y>>8&3))<<8)+(((x>>10)&(y>>10))<<10);
}
void pushdown(int k){
    if(p[k].tag==2147483648u)return;
    p[k<<1].mx=p[k<<1].mn=p[k<<1].tag=p[k].tag;
    p[k<<1|1].mx=p[k<<1|1].mn=p[k<<1|1].tag=p[k].tag;
    p[k].tag=2147483648u;
}
void update(int k,int l,int r,int x,int y,unsigned v){
    if(l>=x&&r<=y){
        p[k].mx=p[k].mn=p[k].tag=v;
        return;
    }
    pushdown(k);
    int mid=l+r>>1;
    if(x<=mid)update(k<<1,l,mid,x,y,v);
    if(y>mid)update(k<<1|1,mid+1,r,x,y,v);
    p[k].mx=fmx(p[k<<1].mx,p[k<<1|1].mx);
    p[k].mn=fmn(p[k<<1].mn,p[k<<1|1].mn);
}
unsigned qmx(int k,int l,int r,int x,int y){
    if(l>=x&&r<=y)return p[k].mx;
    pushdown(k);
    int mid=l+r>>1;
    unsigned ans=0;
    if(x<=mid)ans=qmx(k<<1,l,mid,x,y);
    if(y>mid)ans=fmx(ans,qmx(k<<1|1,mid+1,r,x,y));
    return ans;
}
unsigned qmn(int k,int l,int r,int x,int y){
    if(l>=x&&r<=y)return p[k].mn;
    pushdown(k);
    int mid=l+r>>1;
    unsigned ans=2147483647;
    if(x<=mid)ans=qmn(k<<1,l,mid,x,y);
    if(y>mid)ans=fmn(ans,qmn(k<<1|1,mid+1,r,x,y));
    return ans;
}
void init(int k,int l,int r){
    p[k].tag=2147483648u;
    if(l==r){
        p[k].mx=p[k].mn=gval(a[l]);
        return;
    }
    int mid=l+r>>1;
    init(k<<1,l,mid);
    init(k<<1|1,mid+1,r);
    p[k].mx=fmx(p[k<<1].mx,p[k<<1|1].mx);
    p[k].mn=fmn(p[k<<1].mn,p[k<<1|1].mn);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    for(int i=1;i<=100;i++){
        int x=i;
        for(int j=0;j<=24;j++)while(x%primes[j]==0)x/=primes[j],tab[j][i]++;
    }
    for(int i=0;i<=24;i++){
        pw[i][0]=1;
        for(int j=1;pw[i][j-1]<=100;j++)pw[i][j]=pw[i][j-1]*primes[i];
    }
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    init(1,1,n);
    while(q--){
        char op;
        int l,r,v;
        cin>>op>>l>>r>>v;
        assert(v<=100);
        if(op=='L'){
            int ans=1,fl=qmx(1,1,n,l,r);
            for(int i=0;i<=24;i++)ans=ans*pw[i][fl&((1<<cbit[i])-1)]%v,fl>>=cbit[i];
            cout<<ans<<'\n';
        }
        if(op=='G'){
            int ans=1,fl=qmn(1,1,n,l,r);
            for(int i=0;i<=24;i++)ans=ans*pw[i][fl&((1<<cbit[i])-1)]%v,fl>>=cbit[i];
            cout<<ans<<'\n';
        }
        if(op=='C'){
            update(1,1,n,l,r,gval(v));
        }
        if(op=='S'){
            int ans=1,fl=qmn(1,1,n,l,r);
            for(int i=0;i<=24;i++)ans=ans*(1+(fl&((1<<cbit[i])-1)))%v,fl>>=cbit[i];
            cout<<ans<<'\n';
        }
    }
}
```
[submission](https://www.luogu.com.cn/record/295062749)
:::
