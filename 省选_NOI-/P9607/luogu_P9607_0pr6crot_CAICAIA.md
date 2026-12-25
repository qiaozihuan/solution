# P9607 [CERC2019] Be Geeks 题解

## 思路

学校模拟赛考了这个题，场切了。

先考虑这个式子如何求 $\sum\limits_{i=1}^n\sum\limits_{j=i}^n\max\{a_i,a_{i+1},...,a_j\}$。

很套路，极值分治。

对于一个区间 $\left[l,r\right]$ 找到最大值位置 $mid$，计算跨过 $mid$ 的答案为 $a_{mid}\times \left(mid-l+1\right)\times \left(r-mid+1\right)$，然后再分治左区间和右区间即可。

笛卡尔树可以 $\mathcal{O\left(n\right)}$ 完成。

现在考虑加上 $\gcd$ 的版本。

对于一个区间 $\left[l,r\right]$ 记他的前缀 $\gcd$ 数组为 $b$。

根据 $\gcd$ 的性质，$b$ 一定是单调递减的，而且 $b_{i+1}$ 为 $b_i$ 的因数。

而这个区间的变化次数为 $log_2 V$ 次，证明：每次 $\gcd$ 都至少变为原来的一半，因为最小质因数是 $2$。

利用这个性质和单调递减性，可以利用二分求出若干个最长连续的区间 $\left[i,j\right]$，使得对于在区间中的所有数 $k$ ，$\gcd\left(a_l,a_{l+1},...,a_k\right),k\in\left[i,j\right]$ 均相等。

这样在 $\left[l,mid\right]$ 和 $\left[mid,r\right]$ 分别正着做一遍二分，反着做一遍二分即可。

最后暴力枚举所有二分的区间，时间复杂度 $\mathcal{O\left(log^2V\right)}$。

最后答案为 $\sum\limits_{mid=1}^n\sum\limits_{i=1}^{cnt_l}\sum\limits_{j=i}^{cnt_r}
val_{mid}\times siz_i\times siz_j\times gcd_i\times gcd_j$ 。

![](https://s21.ax1x.com/2024/09/02/pAVkT4H.jpg)

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MO=1000000007,INF=0x3f3f3f3f,MX=200010;
struct node{
    int lc,rc;
    int siz;
    int l,r;
}tree[MX];
int input[MX]={0},n;
void dfs(int now){
    if(!now)  return ;
    tree[now].l=tree[now].r=now;
    dfs(tree[now].lc),dfs(tree[now].rc);
    tree[now].siz+=tree[tree[now].lc].siz+tree[tree[now].rc].siz+1;
    if(tree[now].lc)  tree[now].l=tree[tree[now].lc].l;
    if(tree[now].rc)  tree[now].r=tree[tree[now].rc].r;
}
int lg[MX]={0},st[MX][30]={0};
void build_st(){
    for(int i=2;i<MX;i++)  lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++)  st[i][0]=input[i];
    for(int j=1;j<=lg[n];j++)
        for(int i=1;i+(1<<j-1)-1<=n;i++)
            st[i][j]=__gcd(st[i][j-1],st[i+(1<<j-1)][j-1]);
}
inline int cy(int l,int r){
    return __gcd(st[l][lg[r-l+1]],st[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);
}
long long siz_l[MX]={0},siz_r[MX]={0},cnt_l;
long long val_l[MX]={0},val_r[MX]={0},cnt_r;
void ef_left(int l,int r){
    int i=r;cnt_l=0;
    while(l<=i){
        int lef=l,rig=i,mid,ans=i,now=cy(i,r);
        while(lef<=rig){
            mid=(lef+rig)>>1;
            if(cy(mid,r)==now)  rig=mid-1,ans=mid;
            else  lef=mid+1;
        }
        siz_l[++cnt_l]=i-ans+1,val_l[cnt_l]=now;
        i=ans-1;
    }
}
void ef_right(int l,int r){
    int i=l;cnt_r=0;
    while(i<=r){
        int lef=i,rig=r,mid,ans=i,now=cy(l,i);
        while(lef<=rig){
            mid=(lef+rig)>>1;
            if(cy(l,mid)==now)  lef=mid+1,ans=mid;
            else  rig=mid-1;
        }
        siz_r[++cnt_r]=ans-i+1,val_r[cnt_r]=now,i=ans+1;
    }
}
long long sum=0;
void meg(int now){
    if(!now)  return ;
    meg(tree[now].lc),meg(tree[now].rc);
    ef_left(tree[now].l,now),ef_right(now,tree[now].r);
    for(int i=1;i<=cnt_l;i++)for(int j=1;j<=cnt_r;j++)  sum=(sum+(((((siz_l[i]*siz_r[j])%MO)*__gcd(val_l[i],val_r[j]))%MO)*input[now])%MO)%MO;
}
signed main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++)scanf("%d",&input[i]);
    stack<int>st;int root=0;
    for(int i=1;i<=n;i++){
        int now=0;
        while(!st.empty()&&input[st.top()]<input[i])  now=st.top(),st.pop();
        if(st.empty())  root=i;
        else  tree[st.top()].rc=i;
        tree[i].lc=now;st.push(i);
    }
    dfs(root);build_st();
    meg(root);
    printf("%lld",sum);
    return 0;
}//P9607
```
