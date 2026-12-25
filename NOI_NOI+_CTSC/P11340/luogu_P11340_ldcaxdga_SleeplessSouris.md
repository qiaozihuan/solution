还挺有趣的一道思维题，就是数据结构部分一开始容易想歪，走上正道就很容易做出来了。

先解决单组询问。

首先发现可以获胜的一定是一个排列中的一个前缀：否则一定存在 $i<j$，满足 $i$ 不能获胜，$j$ 可以获胜，而 $i$ 可以通过让 $j$ 打完除了 $i$ 的人之后输给 $i$ 的方式获胜，矛盾。

假设 $[1,x]$ 的人可以获胜，那么我们发现三个排列中 $[1,x]$ 的三个前缀组成的集合相同。证明可以考虑建图，形成一个类似竞赛图的结构，缩点后只有最头上的 SCC 获胜。

那么现在就是要找到最靠前的分割点。我一开始一直在想怎么哈希（NOI 24 D1T1 后遗症了属于是），倒也确实有个做法：维护三进制异或哈希，那么相当于查询序列中第一个 $0$，可以用分块维护。

不过这太搞笑了，我们想个正经做法。考虑在每个人在三个排列中最靠后的位置打个 $+1$ 的 tag，那么符合条件的前缀必须满足长度等于三倍标记前缀和。那么我们可以维护 $x-3c$ 的值，容易发现其 $\ge 0$，所以只需要维护最小值即可，用线段树二分求最小的 $x$。时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
using namespace std;
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(!isdigit(ch)){if(ch=='-')f=-f;ch=getchar();}
    while(isdigit(ch))x=x*10+ch-'0',ch=getchar();
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=1e5+9;
ll n,m,a[4][N],rk[4][N];
ll tr[N<<2],tag[N<<2];
void Pushtag(ll x,ll k){
    tr[x]+=k,tag[x]+=k;
}
void Pushdown(ll x){
    if(!tag[x])return ;
    Pushtag(x<<1,tag[x]);
    Pushtag(x<<1|1,tag[x]);
    tag[x]=0;
}
void Pushup(ll x){
    tr[x]=min(tr[x<<1],tr[x<<1|1]);
}
void Build(ll x,ll l,ll r){
    if(l==r)return tr[x]=l,void();
    ll mid=(l+r)>>1;
    Build(x<<1,l,mid);
    Build(x<<1|1,mid+1,r);
    Pushup(x);
}
void Upd(ll x,ll l,ll r,ll ql,ll qr,ll k){
    if(ql<=l&&r<=qr)return Pushtag(x,k),void();
    ll mid=(l+r)>>1;
    Pushdown(x);
    if(ql<=mid)Upd(x<<1,l,mid,ql,qr,k);
    if(qr>mid)Upd(x<<1|1,mid+1,r,ql,qr,k);
    Pushup(x);
}
ll Query(ll x,ll l,ll r){
    if(l==r)return l;
    ll mid=(l+r)>>1;
    Pushdown(x);
    if(tr[x<<1]==0)return Query(x<<1,l,mid);
    return Query(x<<1|1,mid+1,r);
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read(),m=read();
    rep(i,1,3){
        rep(j,1,n)a[i][j]=read(),rk[i][a[i][j]]=j;
    }
    Build(1,1,n);
    rep(i,1,n)Upd(1,1,n,max({rk[1][i],rk[2][i],rk[3][i]}),n,-1);
    while(m--){
        ll op=read(),p=read();
        if(op==1){
            ll pos=Query(1,1,n);
            if(rk[1][p]<=pos)puts("DA");
            else puts("NE");
        }
        else {
            ll x=read(),y=read();
            Upd(1,1,n,max({rk[1][x],rk[2][x],rk[3][x]}),n,1);
            Upd(1,1,n,max({rk[1][y],rk[2][y],rk[3][y]}),n,1);
            swap(a[p][rk[p][x]],a[p][rk[p][y]]);
            swap(rk[p][x],rk[p][y]);
            Upd(1,1,n,max({rk[1][x],rk[2][x],rk[3][x]}),n,-1);
            Upd(1,1,n,max({rk[1][y],rk[2][y],rk[3][y]}),n,-1);
        }
    }
    cerr<<"\n"<<clock()*1000.0/CLOCKS_PER_SEC<<"ms\n";
    return 0;
}
//g++ -std=c++14 -O2 -Wall -Wextra B.cpp -o B
```
