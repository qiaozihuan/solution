提供一种好写且跑的很快的做法。

## 题意

有一些跳板，A 只能往右走，B 只能往左走，都可以通过跳板走，给定两个人初始位置 $a,b$，问是否能在保证 A 的位置一直小于 B 的位置情况下，两个人走到 $c,d$。

## 思路

只需要满足 A 最后可以到达的位置 $\le c$ 与 B 最后可以到达的位置 $\ge d$ 即可。考虑两个人是怎么走的，每一次都是一个人先自己走一点然后往反方向跳，于是一定有一个缝隙，设当前两个人在 $l,r$，只需要维护 $[l,r-1]$ 往左做多跳到那里，和 $[l+1,r]$ 往右最多跳到哪里，就可以暴力的跳了，但是这样是 $O(nq)$ 的，于是倍增优化即可。具体的，$L_i$ 代表 A 位于 $i$ 时跳到的最左位置，$R_i$ 代表 B 位于 $i+1$ 时跳到的最右位置，每一轮 $L_i'=\min_{j=L_i}^{R_i-1}L_j,R_i'=\max_{j=L_i}^{R_i-1}R_j$，迭代 $\log n$ 轮即可，使用 ST 表维护区间 RMQ。对于查询判断是否满足 $\min_{i=a}^{b-1} L_i\le c,\max_{i=a}^{b-1}R_i\ge d$，时间复杂度 $O(n\log^2 n+q)$。不过由于常数很小且跑不满，实际速度快于建边写法。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
int pl[N],pr[N],L[N],R[N],A[21][N],B[21][N],lg[N],f[N],g[N];
int n,m,q;
void init_st()
{
    for(int i=1;i<=n;i++) A[0][i]=L[i],B[0][i]=R[i];
    for(int j=1;j<=lg[n];j++)
        for(int i=1;i+(1<<j)-1<=n;i++)
            A[j][i]=min(A[j-1][i],A[j-1][i+(1<<(j-1))]),B[j][i]=max(B[j-1][i],B[j-1][i+(1<<(j-1))]);
}
int amn(int l,int r)
{
    int k=lg[r-l+1];
    return min(A[k][l],A[k][r-(1<<k)+1]);
}
int amx(int l,int r)
{
    int k=lg[r-l+1];
    return max(B[k][l],B[k][r-(1<<k)+1]);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
    memset(pl,0x3f,sizeof(pl));
    for(int i=1;i<=m;i++)
    {
        int u,v;
        cin>>u>>v;
        if(u<v) pr[u]=max(pr[u],v);
        else pl[u]=min(pl[u],v);
    }
    for(int i=1;i<n;i++)
        L[i]=min(i,pl[i]),R[i]=max(i+1,pr[i+1]);
    for(int T=1;T<=20;T++)
    {
        int fg=0;
        init_st();
        for(int i=1;i<n;i++) f[i]=amn(L[i],R[i]-1),g[i]=amx(L[i],R[i]-1);
        for(int i=1;i<n;i++) fg|=(L[i]!=f[i]||R[i]!=g[i]),L[i]=f[i],R[i]=g[i];
        if(!fg) break;
    }
    init_st();
    cin>>q;
    while(q--)
    {
        int l,r,x,y;
        cin>>l>>r>>x>>y;
        if(amn(l,r-1)<=x&&amx(l,r-1)>=y) cout<<"YES\n";
        else cout<<"NO\n";
    }
    return 0;
}
```
