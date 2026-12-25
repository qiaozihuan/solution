这是一个复杂度为 $O(Q\log Q(\log Q+\log V))$ 的较劣做法，但是代码应该比较好写，而且思路比较直观。

我们考虑一个结论：令 $f_i$ 为 $1$ 到 $i$ 的路径上的边的边权异或和，那么 $f_x$ 异或上 $f_y$ 就是 $x$ 到 $y$ 路径上所有边的边权异或和。也就是说这个问题本质上还是点权的问题。

考虑离线，我们先把整棵树建出来，并标上 dfs 序。那么如果一个点 $x$ 对一个询问 $q$ 有贡献的话，显然要满足：

+ $x$ 出现时间在 $q$ 前。

+ $x$ 的 dfs 序在某一个区间（即 $q$ 询问中目标子树的 dfs 序区间，这显然连续）内。

这是一个三维偏序，我们可以考虑 cdq 分治。

具体地，我们对时间维分治。对一个区间分治时，我们先递归分治左右两半，然后考虑从这个区间左半对右半的贡献。我们把左半部分所有点（即第一类操作）按照 dfs 离散化，然后建立可持久化 trie，然后再右半部分查询时可以直接 `lower_bound` 找出这个询问的目标子树对应的离散化后的区间，然后直接在可持久化 trie 上查即可。

可持久化 trie 这部分就是经典问题了。

有一个细节要注意，就是一开始先要加上根节点。（即代码注释中特别标记的地方）

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
int n,val[N],ans[N],dfn[N],tot,ed[N];
vector<int>G[N];
struct opt {
    bool t;
    int x,y;
}q[N];
struct query {
    bool t;
    int val,x,y,id;
    inline bool operator<(query o) {return x<o.x;}
}a[N];
void dfs(int p) {
    dfn[p]=++tot;
    for (auto x:G[p]) dfs(x);
    ed[p]=tot;
    return;
}
int cnt,rt[N],b[N];
struct node {
    int dat,ch[2];
}tr[N<<5];
int upd(int cur,int x,int pos) {
    int p=++cnt;
    tr[p]=tr[cur],tr[p].dat++;
    if (pos<0) return p;
    int res=(x>>pos)&1;
    tr[p].ch[res]=upd(tr[cur].ch[res],x,pos-1);
    return p;
}
inline int get(int p,int q,int x) {
    int ans=0;
    for (int i=30;i>=0;i--) {
        int res=(x>>i)&1;
        if (tr[tr[p].ch[res^1]].dat-tr[tr[q].ch[res^1]].dat) {
            ans|=(1<<i),p=tr[p].ch[res^1],q=tr[q].ch[res^1];
        } else {
            p=tr[p].ch[res],q=tr[q].ch[res];
        }
    }
    return ans;
}
void cdq(int l,int r) {
    if (l==r) return;
    int mid=(l+r)>>1;
    cdq(l,mid);
    for (int i=1;i<=cnt;i++) tr[i]={};
    int tot=0;
    cnt=rt[0]=0;
    for (int i=l;i<=mid;i++) {
        if (!a[i].t) {
            tot++,b[tot]=a[i].x;
            rt[tot]=upd(rt[tot-1],a[i].val,30);
        }
    }
    for (int i=mid+1;i<=r;i++) {
        if (a[i].t) {
            int l=lower_bound(b+1,b+tot+1,a[i].x)-b;
            int r=upper_bound(b+1,b+tot+1,a[i].y)-b-1;
            ans[a[i].id]=max(ans[a[i].id],get(rt[r],rt[l-1],a[i].val));
        }
    }
    cdq(mid+1,r);
    sort(a+l,a+r+1);
    return;
}
char op[11];
int main() {
    scanf("%d",&n);
    int ncnt=1;
    for (int i=1;i<=n;i++) {
        scanf("%s",op);
        int x,y;
        if (op[0]=='A') {
            scanf("%d %d",&x,&y);
            val[++ncnt]=val[x]^y;
            G[x].push_back(ncnt);
            q[i].x=ncnt,q[i].y=val[ncnt];
        } else {
            scanf("%d %d",&x,&y);
            q[i].t=1,q[i].x=x,q[i].y=y;
        }
    }
    dfs(1);
    a[0]={0,0,dfn[1]};//！！！！！
    for (int i=1;i<=n;i++) {
        a[i].t=q[i].t,a[i].id=i;
        if (q[i].t) a[i].val=val[q[i].x],a[i].x=dfn[q[i].y],a[i].y=ed[q[i].y];
        else a[i].val=q[i].y,a[i].x=dfn[q[i].x];
    }
    cdq(0,n);
    for (int i=1;i<=n;i++) if (q[i].t) printf("%d\n",ans[i]);
    return 0;
}
```
