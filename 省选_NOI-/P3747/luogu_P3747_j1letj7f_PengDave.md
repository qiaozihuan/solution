# 前置知识
建议在做这道题目前先做一做[这道](https://www.luogu.com.cn/problem/P4145)和[这一道](https://www.luogu.com.cn/problem/P4139)。

1. 线段树（都写这种难度的题了）
2. 光速幂
3. 扩展欧拉定理：
![](https://cdn.luogu.com.cn/upload/image_hosting/o5c4vx0u.png)
# 思路
由[这道题](https://www.luogu.com.cn/problem/P4139)知道每一个点在 $O(\log{p})$ 次操作后值不会变，因此我们记录下每个点最多的操作次数，在操作会改变值时暴力单点修改，否则不变就行了。

至于具体修改怎么求呢，我们直接递归解决，注意判断指数与 $\varphi(p)$ 的大小关系。同时我们发现如果我们使用快速幂，时间复杂度就是 $O(n\log^3{n})$ 的，是过不了的。但此时我们发现底数是固定的，因此我们可以使用光速幂，具体地，预处理出 $c^1,c^2\dots c^{\lfloor\sqrt{p}\rfloor}$ 和 $c^{1\lfloor\sqrt{p}\rfloor},c^{2\lfloor\sqrt{p}\rfloor}\dots c^{(\lfloor\sqrt{p}\rfloor)^{2}}$，求 $c^{b}$ 使用 $c^{b\ \bmod\ \lfloor\sqrt{p}\rfloor}\times c^{\lfloor b\div\lfloor\sqrt{p}\rfloor\rfloor}$ 即可。于是时间复杂度被优化成了 $O(n\log^2{n})$。

:::info[code]
```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<cstring>
#include<cmath>
#include<cstdio>
#include<bitset>
using namespace std;
typedef long long ll;
ll n,m,p,c;
inline void readl(ll &x){
    x=0;
    char ch=getchar();
    while(!isdigit(ch)){
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return;
}
inline ll calc_phi(ll n){
    ll ans=n;
    for(ll i=2;i*i<=n;i++){
        if(n%i==0){
            ans=ans/i*(i-1);
            while(n%i==0){
                n/=i;
            }
        }
    }
    if(n>1){
        ans=ans/n*(n-1);
    }
    return ans;
}
ll phi[200];
int maxt=0;
ll qpow[200][20010][2],pf[200][20010][2];
inline void Init(){
    phi[0]=p;
    while(phi[maxt]>1){
        maxt++;
        phi[maxt]=calc_phi(phi[maxt-1]);
    }
    phi[++maxt]=1;
    for(int i=0;i<=maxt;i++){
        qpow[i][0][0]=1;
        if(phi[i]==1){
            pf[i][0][0]=1;
            qpow[i][0][0]=0;
        }
        for(int j=1;j<=20000;j++){
            qpow[i][j][0]=qpow[i][j-1][0]*c;
            if(qpow[i][j][0]>=phi[i]){
                qpow[i][j][0]%=phi[i];
                pf[i][j][0]=1;
            }
            pf[i][j][0]|=pf[i][j-1][0];
        }
    }
    for(int i=0;i<=maxt;i++){
        qpow[i][0][1]=1;
        if(phi[i]==1){
            pf[i][0][1]=1;
            qpow[i][0][1]=0;
        }
        pf[i][1][1]=pf[i][20000][0];
        for(int j=1;j<=20000;j++){
            qpow[i][j][1]=qpow[i][j-1][1]*qpow[i][20000][0];
            if(qpow[i][j][1]>=phi[i]){
                qpow[i][j][1]%=phi[i];
                pf[i][j][1]=1;
            }
            pf[i][j][1]|=pf[i][j-1][1];
        }
    }
    return;
}
bool flag;
inline ll ksm(ll b,ll p){
    flag=0;
    ll res=qpow[p][b%20000][0]*qpow[p][b/20000][1];
    if(res>=phi[p]||pf[p][b%20000][0]||pf[p][b/20000][1]){
        res%=phi[p];
        flag=1;
    }
    return res;
}
ll dfs(ll k,int dep,int mdep){
    flag=0;
    if(dep==mdep){
        if(k>=phi[dep]){
            k%=phi[dep];
            flag=1;
        }
        return k;
    }
    ll t=dfs(k,dep+1,mdep);
    return ksm(flag?t+phi[dep+1]:t,dep);
}
ll a[50010];
struct node{
    ll val;
    int mint;
    node(){
        val=0;
        mint=0;
    }
}tree[50010<<2];
inline void pushup(int u){
    tree[u].val=tree[u<<1].val+tree[u<<1|1].val;
    if(tree[u].val>=p){
        tree[u].val-=p;
    }
    tree[u].mint=min(tree[u<<1].mint,tree[u<<1|1].mint);
    return;
}
void build(int l,int r,int u){
    if(l==r){
        tree[u].val=a[l];
        return;
    }
    int mid=(l+r)>>1;
    build(l,mid,u<<1);
    build(mid+1,r,u<<1|1);
    pushup(u);
    return;
}
void update(int l,int r,int L,int R,int u){
    if(tree[u].mint>=maxt){
        return;
    }
    if(L==R){
        tree[u].mint++;
        tree[u].val=dfs(a[L],0,tree[u].mint);
        return;
    }
    int mid=(L+R)>>1;
    if(l<=mid&&tree[u<<1].mint<maxt){
        update(l,r,L,mid,u<<1);
    }
    if(mid<r&&tree[u<<1|1].mint<maxt){
        update(l,r,mid+1,R,u<<1|1);
    }
    pushup(u);
    return;
}
ll query(int l,int r,int L,int R,int u){
    if(l<=L&&R<=r)return tree[u].val;
    int mid=(L+R)>>1;
    ll ans=0;
    if(l<=mid)ans+=query(l,r,L,mid,u<<1);
    if(mid<r)ans+=query(l,r,mid+1,R,u<<1|1);
    if(ans>=p)ans-=p;
    return ans;
}
int main(){
    readl(n);readl(m);readl(p);readl(c);
    Init();
    for(int i=1;i<=n;i++){
        readl(a[i]);
    }
    build(1,n,1);
    while(m--){
        ll op,l,r;
        readl(op); readl(l);readl(r);
        if(op==0){
            update(l,r,1,n,1);
        }else{
            cout<<query(l,r,1,n,1)<<endl;
        }
    }
    return 0;
}
```
:::
