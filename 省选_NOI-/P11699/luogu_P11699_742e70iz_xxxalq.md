[题目链接](https://www.luogu.com.cn/problem/P11699)

这道题一共花费了我 $4$ 个小时的时间，简直燃尽了。

首先我们先要知道一次询问合并的两个区间 $[l1,r1],[l2,r2]$。这里我用的方法是用每个区间的左端点来表示这个区间。最初一共有 $n$ 对三元组分别表示区间的左端点、右端点和编号，找到第 $k$ 个区间的方法就是直接二分这个编号，之后我们把第一个区间的右端点改成第二个区间的右端点即可完成合并，合并完成之后将从第二个区间开始后面的区间编号都减 $1$，左右端点可以用普通数组维护，编号需要支持区间修改和单点查询，可以用差分加树状数组维护。这部分的时间复杂度是 $O(n\log n)$。

发现答案 $\sum_{i=l}^{r} (\min(l_i,r_i)-h_i)$ 可以拆开成两部分 $\sum_{i=l}^{r} \min(l_i,r_i)-\sum_{i=l}^{r}h_i$，后面的部分可以前缀和简单处理，重点是第一部分。我们把合并之后总区间 $[l1,r2]$ 的最大值的位置设为 $p_1,p_2,\dots,p_m$，设 $x,y$ 分别是最左边和最右边的最大值，即 $x=p_1,y=p_m$，$x,y$ 可以用两个存储下标的 st 表维护。显然对于所有的 $x\le i\le y$，都有 $\min (l_i,r_i)=l_i=r_i=h_x=h_y$。那么我们只需要考虑最大值两端的部分。

考虑左边部分 $[l_1,x)$，右边同理。这个区间里的 $r_i$ 都等于 $h_x$，因为 $h_x$ 是整个区间的最大值，所以我们只需要快速算出 $\sum_{i=l_1}^{x-1} l_i$，可以发现这就是前缀最大值的和，我们用线段树来维护这个最大值，显然也还要维护后缀最大值，所以需要两颗线段树。每次求出当前区间内的前缀最大值。当 $x \le r_1$ 时，$[l_1,x)$ 的前缀最大值就不需要更新了，后缀最大值需要更新成原来的后缀最大值和区间 $[l_2,r_2]$ 的最大值二者的最大值，因为我们合并了这两个区间。当 $x \ge l_2$，$[l_2,x)$ 的前缀最大值需要考虑到 $[l_1,r_1]$ 的情况，而 $[l_1,r_1]$ 的后缀最大值则需要变成 $h_x$。具体怎么更新呢？我们注意到前缀最大值和后缀最大值都是具有单调性的，所以我们线段树上二分找到第一个需要修改的位置再做区间修改即可，普通二分是两个 $\log$ 的但是也能过。之后我们就可以愉快的查询前缀最大值或者后缀最大值的和了。由此可见我们的线段树需要实现区间覆盖和区间求和。这部分的复杂度是 $O(n\log n)$。

总时间复杂度 $O(n\log n)$。

```cpp
//code by xxxalq
#include<bits/stdc++.h>
#define ll long long
#define mid ((t[p].l+t[p].r)/2)
using namespace std;

const int maxn=100003;

int read(){
    int x=0,f=1,ch=getchar();
    while(ch<48||ch>57){
        if(ch==45){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>=48&&ch<=57){
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    return x*f;
}

inline int lowbit(int x){
    return x&-x;
}

struct sgt{
    int l,r,mk[2];
    ll v[2];
}t[maxn<<2];

void pushup(int p){
    for(int i=0;i<2;i++){
        t[p].v[i]=t[p<<1].v[i]+t[p<<1|1].v[i];
    }
    return;
}

void pushdown(int p){
    for(int i=0;i<2;i++){
        int x=t[p].mk[i];
        if(x==0){
            continue;
        }
        t[p].mk[i]=0;
        t[p<<1].v[i]=1LL*x*(t[p<<1].r-t[p<<1].l+1);
        t[p<<1|1].v[i]=1LL*x*(t[p<<1|1].r-t[p<<1|1].l+1);
        t[p<<1].mk[i]=t[p<<1|1].mk[i]=x;
    }
    return;
}

ll query_sum(int p,int l,int r,int i){
    if(l>r){
        return 0;
    }
    if(l<=t[p].l&&t[p].r<=r){
        return t[p].v[i];
    }
    pushdown(p);
    ll res=0;
    if(l<=mid){
        res=query_sum(p<<1,l,r,i);
    }
    if(r>mid){
        res+=query_sum(p<<1|1,l,r,i);
    }
    return res;
}

void update(int p,int l,int r,int i,int val){
    if(l>r){
        return;
    }
    if(l<=t[p].l&&t[p].r<=r){
        t[p].v[i]=1LL*val*(t[p].r-t[p].l+1);
        t[p].mk[i]=val;
        return;
    }
    pushdown(p);
    if(l<=mid){
        update(p<<1,l,r,i,val);
    }
    if(r>mid){
        update(p<<1|1,l,r,i,val);
    }
    pushup(p);
    return;
}

int n,a[maxn],stL[20][maxn],stR[20][maxn],c[maxn],d[maxn];

ll S[maxn];

pair<int,int>duan[maxn];

void build(int p,int l,int r){
    t[p].l=l,t[p].r=r;
    if(l==r){
        t[p].v[0]=t[p].v[1]=a[l];
        return;
    }
    build(p<<1,l,mid);
    build(p<<1|1,mid+1,r);
    pushup(p);
    return;
}

int queryL(int l,int r){
    int len=log2(r-l+1);
    return a[stL[len][l]]>=a[stL[len][r-(1<<len)+1]]?stL[len][l]:stL[len][r-(1<<len)+1];
}   

int queryR(int l,int r){
    int len=log2(r-l+1);
    return a[stR[len][r-(1<<len)+1]]>=a[stR[len][l]]?stR[len][r-(1<<len)+1]:stR[len][l];
}

int queryc(int x){
    int res=0;
    while(x){
        res+=c[x];
        x-=lowbit(x);
    }
    return res;
}

void addc(int x,int v=1){
    while(x<=n){
        c[x]+=v;
        x+=lowbit(x);
    }
    return;
}

int queryd(int x){
    int res=0;
    while(x){
        res+=d[x];
        x-=lowbit(x);
    }
    return res;
}

void addd(int x,int v=1){
    while(x<=n){
        d[x]+=v;
        x+=lowbit(x);
    }
    return;
}

void solve(int l1,int r1,int l2,int r2,int idx){
    int x=queryL(l1,r2),y=queryR(l1,r2);
    // cout<<l1<<' '<<r1<<' '<<l2<<' '<<r2<<'\n';
    ll res=1LL*a[x]*(y-x+1);
    if(y<=r1){
        res+=query_sum(1,l2,r2,1);
        int maxx=a[queryL(l2,r2)];
        int l=y+1,r=r1,m;
        while(l<r){
            m=(l+r)/2;
            if(a[queryL(m,r1)]<maxx){
                r=m;
            }else{
                l=m+1;
            }
        }
        if(query_sum(1,l,l,1)<maxx){
            update(1,l,r1,1,maxx);
        }
        update(1,l2,r2,0,a[y]);
        res+=query_sum(1,y+1,r1,1);
    }else{
        res+=query_sum(1,y+1,r2,1);
    }
    if(x>=l2){
        res+=query_sum(1,l1,r1,0);
        int maxx=a[queryL(l1,r1)];
        int l=l2,r=x-1;
        while(l<r){
            int m=(l+r+1)/2;
            if(a[queryL(l2,m)]<maxx){
                l=m;
            }else{
                r=m-1;
            }
        }
        if(query_sum(1,l,l,0)<maxx){
            update(1,l2,l,0,maxx);
        }
        update(1,l1,r1,1,a[x]);
        res+=query_sum(1,l2,x-1,0);
    }else{
        res+=query_sum(1,l1,x-1,0);
    }
    if(x<l2&&y>r1){
        update(1,l1,r1,1,a[x]);
        update(1,l2,r2,0,a[y]);
    }
    cout<<res-S[r2]+S[l1-1]<<'\n';
    return;
}

int main(){
    freopen("a.in","r",stdin);
    freopen("a.out","w",stdout);
    n=read();
    for(int i=1;i<=n;i++){
        stL[0][i]=stR[0][i]=i;
        a[i]=read();
        S[i]=S[i-1]+a[i];
        duan[i]=make_pair(i,i);
        addd(i);
    }
    build(1,1,n);
    for(int j=1;(1<<j)<=n;j++){
        for(int i=1;i+(1<<j)-1<=n;i++){
            stL[j][i]=(a[stL[j-1][i]]>=a[stL[j-1][i+(1<<(j-1))]]?stL[j-1][i]:stL[j-1][i+(1<<(j-1))]);
            stR[j][i]=(a[stR[j-1][i+(1<<(j-1))]]>=a[stR[j-1][i]]?stR[j-1][i+(1<<(j-1))]:stR[j-1][i]);
        }
    }
    for(int i=1;i<n;i++){
        int k=read(),l=1,r=n,m,l1,r1,l2,r2;
        while(l<r){
            m=(l+r)/2;
            if(queryd(m)>=k){
                r=m;
            }else{
                l=m+1;
            }
        }
        int tmp=l;
        l1=duan[l].first,r1=duan[l].second;
        l=1,r=n;
        while(l<r){
            m=(l+r)/2;
            if(queryd(m)>=k+1){
                r=m;
            }else{
                l=m+1;
            }
        }
        l2=duan[l].first,r2=duan[l].second;
        duan[tmp].second=r2;
        solve(l1,r1,l2,r2,i);
        addd(l,-1);
    }
    return 0;
}
```
