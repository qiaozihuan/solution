## 前言

还挺好玩的。

## Solution

贡献是区间 $\max $ 和区间 $\gcd $ 的乘积。

考虑套路最值分治，固定一个区间的 $\max $。

现在问题转化成：给出 $L,R,k$，求所有左端点在 $[L, k]$，右端点在 $[k, R]$ 的区间的 $\gcd $ 和。

再考虑一个最值分治的经典结论，我们知道 $\sum\min(k-L+1,R-k+1)$ 是 $O(n\log n)$ 的。

因此每一层遍历较短的一侧，计算较长一侧的所有前缀 $\gcd $ 之和。之后我们假设左侧区间较短，即我们需要计算右侧区间关于左侧区间后缀的前缀 $\gcd $ 和。

$\gcd $ 有一个众所周知的性质：前缀 $\gcd $ 至多有 $O(\log V)$ 个颜色段。

所以用 ST 表求区间 $\gcd $，用分治求所有右侧区间的前缀 $\gcd $ 即可。

---

时间复杂度可能是 $O(n\log^{2 + \varepsilon} n)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

// Fast IO...

// Modint Operations...

#define __gcd gcd
// 加上上面这个就卡过去了。神秘。

int n;
int a[200010];

int stk[200010],stk_top;
int L[200010],R[200010],lc[200010],rc[200010];

int st[18][200010];
void stinit(){
    for(int i=1;i<=n;i++) st[0][i]=a[i];
    for(int j=1;(1<<j)<=n;j++) for(int i=1;i+(1<<j)-1<=n;i++) st[j][i]=__gcd(st[j-1][i],st[j-1][i+(1<<(j-1))]);
}

static inline int query(int l,int r){
    int plen=__lg(r-l+1);
    return __gcd(st[plen][l],st[plen][r-(1<<plen)+1]);
}

ulong long solveL(int pos,int l,int r){
    int wl=query(pos,l),wr=query(pos,r);
    if(wl==wr) return mul(wl,r-l+1);
    int mid=(l+r)>>1;
    return add(solveL(pos,l,mid),solveL(pos,mid+1,r));
}

ulong long solveR(int l,int r,int pos){
    int wl=query(l,pos),wr=query(r,pos);
    if(wl==wr) return mul(wl,r-l+1);
    int mid=(l+r)>>1;
    return add(solveR(l,mid,pos),solveR(mid+1,r,pos));
}

ulong long solve(int k){
    if(!k) return 0;
    int l=L[k],r=R[k];
    
    ulong long ans=0;
    if(k-l+1<=r-k+1) for(int i=l;i<=k;i++) cadd(ans,solveL(i,k,r));
    else for(int i=k;i<=r;i++) cadd(ans,solveR(l,k,i));
    cmul(ans,a[k]);

    cadd(ans,solve(lc[k]));
    cadd(ans,solve(rc[k]));

    return ans;
}

int main(){
    read(n);
    for(int i=1;i<=n;i++) read(a[i]);
    stinit();

    a[n+1]=inf;
    for(int i=1;i<=n+1;i++){
        int p=0;
        while(stk_top&&a[stk[stk_top]]<=a[i]) p=stk[stk_top],R[stk[stk_top]]=i-1,stk_top--;
        rc[stk[stk_top]]=i,lc[i]=p,L[i]=stk[stk_top]+1,stk[++stk_top]=i;
    }println(solve(lc[n+1]));
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
