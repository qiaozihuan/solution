# [JOISC 2017] 幽深府邸 / Long Mansion

暴力产生美。

::::info[简述题意]

有 $n$ 个房间依次排开，第 $i$ 个房间到第 $i+1$ 个房间之间的通道需要钥匙 $C_i$ 才能打开。

小 R 在第 $i$ 个房间里可以获得 $B_i$ 把钥匙：$A_{i,1},A_{i,2},\cdots,A_{i,B_i}$。

钥匙可以重复获得。

$Q$ 次询问，每次给定 $x,y$，问你是否能从 $x$ 到 $y$。

::::

显然每一个房间 $i$ 可以到达的点是一个区间 $[l_i,r_i]$。因此我们要求出每一个 $l_i,r_i$。

考虑一个 $i$ 最多只能到达 $[l_i,r_i]$ 意味着什么：$l_i-1$ 到 $l_i$ 的钥匙不存在于 $[l_i,r_i]$，$r_i$ 到 $r_i+1$ 的钥匙不存在于 $[l_i,r_i]$。

因此，我们设 $L_i$ 表示 $i$ 到 $i+1$ 的钥匙 $C_i$ 在 $i$ **左侧**第一次出现的位置，$R_i$ 表示 $i$ 到 $i-1$ 的钥匙 $C_{i-1}$ 在 $i$ **右侧**第一次出现的位置。那么对于 $i$ 的可达区间 $[l,r]$，必然满足 $R_l>r\land L_r<l$。称这个条件为**条件一**。

然后又因为对于每一个 $i$，有 $[l,r]$ 存在且唯一，同时 $[l,r]$ 还是最小的满足条件的区间。因此我们只需要分别找到最大的 $l$ 和最小的 $r$ 即可。具体的，找到最大的 $l$ 满足存在一个 $r$ 使得条件一成立；以及找到最小的 $r$ 满足存在一个 $l$ 使得条件一成立。这样的 $[l,r]$ 就是 $i$ 的可达区间。

由于求 $l$ 的过程和求 $r$ 的很相似，在此仅列出 $l$ 的求法。

不妨枚举 $l=1,2,3,\cdots n$ 并找到所有的 $i$ 使得存在 $i\le r$ 满足条件一。首先有 $r<R_l$，因此合法的 $i$ 必然位于 $[l,R_l)$ 内。然后我们需要一个 $r$ 使得 $L_r<l$，且这个 $r$ 应该尽量大以满足 $i\le r$ 的限制。所以我们可以二分和 ST 表求出 $[l,R_l)$ 内最大的 $r'$ 使得 $L_{r'}<l$。那么所有的 $i\in[l,r']$ 的 $i$ 就都无法超过 $l$ 了，$l$ 就会成为一个 $i$ 的候选合法左端点。

最终 $i$ 的左端点就是所有候选端点中最大的那个。由于 $l$ 从小到大枚举，因此每次直接区间赋值即可。我使用 ODT 维护。

右端点的维护同理。

然后我们就解决了这个题目！

::::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=500010,inf=2e9;
int n,c[N],Q,L[N],R[N],ansl[N],ansr[N];
set<int>s[N];
int st[19][N],lg[N];
int qmin(int l,int r){
    if(l>r)return inf;
    int k=lg[r-l+1];
    return min(st[k][l],st[k][r-(1<<k)+1]);
}
int qmax(int l,int r){
    if(l>r)return inf;
    int k=lg[r-l+1];
    return max(st[k][l],st[k][r-(1<<k)+1]);
}
struct node{int l,r,x;};
bool operator<(const node &x,const node &y){return x.l<y.l;}
set<node>S;
using sti=set<node>::iterator;
sti split(int pos){
    sti it=S.lower_bound({pos,0,0});
    if(it!=S.end()&&it->l==pos)return it;
    --it;
    if(it->r<pos)return S.end();
    int l=it->l,r=it->r,x=it->x;
    S.erase(it);
    S.insert({l,pos-1,x});
    return S.insert({pos,r,x}).first;
}
void assign(int l,int r,int x){
    sti itr=split(r+1),itl=split(l);
    S.erase(itl,itr);
    S.insert({l,r,x});
}
int main(){
#ifdef WOIZH
    freopen("long.in","r",stdin);
    freopen("long.out","w",stdout);
#endif
    scanf("%d",&n);
    for(int i=1;i<n;i++)scanf("%d",c+i);
    for(int i=1,x;i<=n;i++){
        scanf("%d",&x);
        for(int j=1,y;j<=x;j++)
            scanf("%d",&y),s[y].insert(i);
    }
    for(int i=1;i<n;i++){
        set<int>::iterator it=s[c[i]].lower_bound(i+1);
        if(it!=s[c[i]].end())R[i+1]=*it;
        else R[i+1]=n+1;
        if(it!=s[c[i]].begin())--it,L[i]=*it;
        else L[i]=0;
    }
    R[1]=n+1,L[n]=0;
    for(int i=1;i<=n;i++)st[0][i]=L[i];
    for(int i=1;i<=18;i++)for(int j=1;j+(1<<i)-1<=n;j++)
        st[i][j]=min(st[i-1][j],st[i-1][j+(1<<i-1)]);
    for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
    S.insert({1,n,0});
    for(int i=1;i<=n;i++){
        int l=i,r=R[i]-1;
        if(l>r||qmin(l,r)>=i)continue;
        while(l<r){
            int mid=l+r+1>>1;
            if(qmin(mid,R[i]-1)<i)l=mid;
            else r=mid-1;
        }
        //[i,mid]->i
        assign(i,l,i);
    }
    for(sti it=S.begin();it!=S.end();it++)for(int j=it->l;j<=it->r;j++)
        ansl[j]=it->x;
    S.clear();S.insert({1,n,n+1});
    for(int i=1;i<=n;i++)st[0][i]=R[i];
    for(int i=1;i<=18;i++)for(int j=1;j+(1<<i)-1<=n;j++)
        st[i][j]=max(st[i-1][j],st[i-1][j+(1<<i-1)]);
    for(int i=n;i>=1;i--){
        int l=L[i]+1,r=i;
        if(l>r||qmax(l,r)<=i)continue;
        while(l<r){
            int mid=l+r>>1;
            if(qmax(L[i]+1,mid)>i)r=mid;
            else l=mid+1;
        }
        //[i,mid]->i
        assign(l,i,i);
    }
    for(sti it=S.begin();it!=S.end();it++)for(int j=it->l;j<=it->r;j++)
        ansr[j]=it->x;
    // for(int i=1;i<=n;i++)cout<<ansl[i]<<" "<<ansr[i]<<"\n";
    // for(int i=1;i<=n;i++)cout<<L[i]<<" ";cout<<"\n";
    // for(int i=1;i<=n;i++)cout<<R[i]<<" ";cout<<"\n";
    scanf("%d",&Q);
    while(Q--){
        int x,y;scanf("%d%d",&x,&y);
        if(ansl[x]<=y&&y<=ansr[x])puts("YES");
        else puts("NO");
    }
    return 0;
}
```

::::
