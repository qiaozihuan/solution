交互库自适应。每次查询会使得结果尽可能劣。

直接单点查的代价是 $1$，无法接受，因此需要使用区间查，想要从中获取有效信息，需要确保查询区间包含在已确认区间中，再根据查询结果约束已确认区间。

由于交互库自适应，对于查询区间 $[l,r]$，需要使得 $n-l=r-1$，也即 $l,r$ 与中点距离相等。

一个基础的想法是三分，将查询 $l,r$ 放到确定区间的三等分点上，交互库会选择 $l$ 的右侧或 $r$ 的左侧，每次确认区间大小减小 $\frac 1 3$，可以获得 72pts。

:::warning[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
pair<int,int> qry(int l,int r){
    printf("? %d %d\n",l,r);
    fflush(stdout);
    int u,res;
    scanf("%d%d",&u,&res);
    return {u,res};
}
int main(){
    int n;
    scanf("%d",&n);
    int l=1,r=n;
    while (l<r){
        // int L=(l*2+r)/3,R=(l+r*2)/3;
        int L=l+(r-l+1)/3,R=l+(r-l+1)*2/3;
        pair<int,int> t=qry(L,R);
        int u=t.first,res=t.second;
        if (res==0) l=u+1;
        if (res==1){
            printf("! %d\n",u);
            return 0;
        }
        if (res==2) r=u-1;
    }
    printf("! %d\n",l);
    return 0;
}
```
:::

三分的问题在于 $l,r$ 不一定在三等分点上，可以选择增大代价减小确认区间大小，也可以选择增大确认区间大小减小代价。两者的关系我们用 DP 来确认。

设 $dp_n$ 为对于长度为 $n$ 的区间，确认唯一值的最小代价，令 $d$ 为 $l,r$ 与中点的距离，$p=n\bmod 2$，有

$$dp_n=\min_{1-p\le d\le\lfloor\frac n 2\rfloor}\left\{\frac 1 {2d+p}+dp_{\lceil\frac n 2\rceil+d-1}\right\}$$

但是转移是 $\mathcal O(n^2)$ 的，如何优化？

发现这是一个 1D/1D dp 方程，不妨换个元，令 $m=\lceil\frac n 2\rceil+d-1=\lfloor\frac n 2\rfloor+p+d-1$，得

$$dp_n=\min_{\lfloor\frac n 2\rfloor\le m\le n-1}\left\{\frac 1 {2m-n+1}+dp_m\right\}$$

发现 $\frac 1 {2m-n+1}$ 是凸的，于是有决策单调性，二分栈维护转移，时间复杂度 $\mathcal O(n\log n)$。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long double ld;
const int N=100100;
const int Inf=0x3f3f3f3f;
pair<int,int> qry(int l,int r){
    printf("? %d %d\n",l,r);
    fflush(stdout);
    int u,res;
    scanf("%d%d",&u,&res);
    return {u,res};
}
ld dp[N];
int pre[N];
int solve(int l,int r){
    if (l==r) return l;
    int n=r-l+1,L=r-pre[n],R=l+pre[n];
    pair<int,int> t=qry(L,R);
    int u=t.first,res=t.second;
    if (res==0) return solve(u+1,r);
    if (res==2) return solve(l,u-1);
    if (res==1) return u;
    return -1;
}
ld w(int j,int i){
    return dp[j]+1.0/(2*j-i+2);
}
struct Node{
    int l,r,x;
}st[N];
int tp=0;
int findb(int p){
    int l=1,r=tp,res=1;
    while (l<=r){
        int mid=(l+r)/2;
        if (st[mid].l<=p) l=mid+1,res=mid;
        else r=mid-1;
    }
    return res;
}
int findc(int p){
    int l=max(st[tp].l,p+1),r=st[tp].r,res=r+1;
    while (l<=r){
        int mid=(l+r)/2;
        if (w(st[tp].x,mid)>w(p,mid)) r=mid-1,res=mid;
        else l=mid+1;
    }
    return res;
}
int main(){
    int n;
    scanf("%d",&n);
    for (int i=1;i<=n;i++) dp[i]=Inf;
    dp[1]=0;
    st[++tp]={2,3,1};
    for (int i=2;i<=n;i++){
        int b=findb(i),j=st[b].x;
        dp[i]=w(j,i);
        pre[i]=j;
        int R=i*2+1;
        while (tp){
            int c=findc(i);
            if (c==st[tp].l) tp--;
            else if (c<=st[tp].r){
                st[tp].r=c-1;
                st[++tp]={c,R,i};
                break;
            }
            else {
                if (c<=R) st[++tp]={c,R,i};
                break;
            }
        }
        if (!tp) st[++tp]={i+1,R,i};
    }
    // for (int i=1;i<=n;i++) cerr << fixed << dp[i] << " \n"[i==n];
    // for (int i=1;i<=n;i++) cerr << pre[i] << " \n"[i==n];
    printf("! %d\n",solve(1,n));
    return 0;
}
```
:::
