AI 使用声明：使用了 ChatGPT 进行了润色，保证人类贡献大于 AI 贡献。

提供一种基于 ST 表、二分和扫描线的做法，边界问题较多，需要注意。

记 $L_i$ 为打开第 $i-1$ 扇门所需的钥匙在门左侧最后出现的位置，$R_i$ 为打开第 $i$ 扇门所需的钥匙在门右侧最先出现的位置。若不存在对应位置，则分别令 $L_i=0$、$R_i=+\infty$。

对于询问 $(x,y)$，若 $x<y$，令 $l=\min\limits_{i=x+1}^{y}L_i,\ r=y$；若 $x>y$，令 $l=y,\ r=\max\limits_{i=y}^{x-1}R_i$。若对应区间内存在无法通过的门，则答案直接为 `NO`。否则，将询问记作 $(l,x,r)$，只需判断 $x$ 能否到达 $l$ 或 $r$。

考虑什么时候无解。存在两扇门分别位于 $x$ 的两侧，且想要通过任意一扇门都必须先通过另一扇门。形式化地，存在 $i,j$ 满足：

$$
l\le i<x<j\le r,\qquad L_j\le i,\quad R_i\ge j
$$

考虑枚举右边界 $j$。我们需要找到最小的 $p$，使得：

$$
\max\limits_{i=\max(1,L_j)}^{p}R_i\ge j
$$

由于前缀最大值单调不减，可以通过 ST 表和二分求出 $p$。此时所有起点 $x\in[p+1,j-1]$ 都会被当前的 $j$ 困住，用树状数组进行区间加、单点查询即可。询问按 $r$ 排序，扫描到 $r$ 时判断对应起点是否被标记即可。由于询问端点的构造方式，扫描时可以忽略 $l$ 的限制。

时间复杂度 $O((n+Q)\log n+K)$，空间复杂度 $O(n\log n+K+Q)$，其中 $K$ 为钥匙出现次数之和。

:::info[代码]

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+10;
int n,c[N],L[N],R[N],Q;
vector<int> pos[N];
int flgor[N],flgol[N];
int gr[N][21],gl[N][21];
inline int qmax(int l,int r)
{
    int len=__lg(r-l+1);
    return max(gr[l][len],gr[r-(1<<len)+1][len]);
}
inline int qmin(int l,int r)
{
    int len=__lg(r-l+1);
    return min(gl[l][len],gl[r-(1<<len)+1][len]);
}
struct query{int l,x,r,qid;}q[N];
bool cmp(query A,query B){return A.r<B.r;}
int c_[N];
inline void upd(int k,int x){for(;k<=n;k+=k&-k)c_[k]+=x;}
inline int qry(int k){int r=0;for(;k;k^=k&-k)r+=c_[k];return r;}
bool ans[N];
int main()
{
    scanf("%d",&n);
    for(int i=1;i<n;i++) scanf("%d",&c[i]);
    for(int i=1,b,a;i<=n;i++)
    {
        scanf("%d",&b);
        while(b--) scanf("%d",&a),pos[a].push_back(i);
    }
    scanf("%d",&Q);
    for(int i=1;i<=n;i++)
    {
        if(i>1)
        {
            vector<int> &v=pos[c[i-1]];
            int p=lower_bound(v.begin(),v.end(),i)-v.begin();
            if(!p) flgor[i]=1;
            else L[i]=v[p-1];
        }
        if(i<n)
        {
            vector<int> &v=pos[c[i]];
            int p=upper_bound(v.begin(),v.end(),i)-v.begin();
            if(p>=(int)v.size()) flgol[i]=1,R[i]=N;
            else R[i]=v[p];
        }
    }
    for(int i=1;i<=n;i++)
        flgor[i]+=flgor[i-1],flgol[i]+=flgol[i-1];
    for(int i=1;i<=n;i++) gr[i][0]=R[i],gl[i][0]=L[i];
    int mxlg=__lg(n)+1;
    for(int j=1;j<=mxlg;j++)
        for(int i=1;i+(1<<j)-1<=n;i++)
        {
            gr[i][j]=max(gr[i][j-1],gr[i+(1<<(j-1))][j-1]);
            gl[i][j]=min(gl[i][j-1],gl[i+(1<<(j-1))][j-1]);
        }

    for(int i=1,x,y,l,r;i<=Q;i++)
    {
        scanf("%d%d",&x,&y);
        if(x<y) l=qmin(x+1,y),r=y,ans[i]=(flgor[y]-flgor[x]>0);
        else l=y,r=qmax(y,x-1),ans[i]=(flgol[x-1]-flgol[y-1]>0);
        q[i]={l,x,r,i};
    }
    sort(q+1,q+Q+1,cmp);
    for(int j=2,i=1;j<=n;j++)
    {
        int l=max(1,L[j]),r=j-1,mid,res=-1;
        while(l<=r)
        {
            mid=(l+r)>>1;
            if(qmax(max(1,L[j]),mid)>=j) res=mid,r=mid-1;
            else l=mid+1;
        }
        if(res>-1) upd(res+1,1),upd(j,-1);
        for(;i<=Q&&q[i].r<=j;i++)
            ans[q[i].qid]|=(qry(q[i].x)>0);
    }
    for(int i=1;i<=Q;i++) puts(ans[i]?"NO":"YES");
    return 0;
}
```

:::
