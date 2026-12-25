## 题意
题目已经很简洁了，自己看[题目](https://www.luogu.com.cn/problem/P15391)去。
## 解法
容易想到用并查集维护合并后的编号。由于我们需要维护合并两个集合的操作，并且包含了集合求 $\max$ 等操作，所以我们考虑用线段树来维护这个东西。

我们考虑维护 $n$ 棵动态开点权值线段树代表对应的集合，对于集合 $S$ 对应的线段树中的每个节点 $u$（对应区间 $[l,r]$），我们维护如下信息：
- $val$：即询问的答案。
- $vala$：$\max a_i[i\in S\cup[l,r]]$，即在 $S$ 且在 $[l,r]$ 中最大的 $a_i$。
- $valb$：$\max b_i[i\in S][i\notin[l,r]]$，即不在 $S$ 中且在 $[l,r]$ 中最大的 $b_i$。

接下来我们考虑如何合并子树信息：
- $vala$：求个 $\max$ 即可。
- $valb$：考虑动态开点线段树的性质，对其儿子是否为空进行分类讨论：
  - 儿子为空，则这个 $S$ 中没有在 $[l,r]$ 中的 $b_i$，所以这个儿子对应的 $valb$ 应为 $\max b_i[i\in[l,r]]$（用 ST 表求出）。
  - 儿子不为空，那么儿子的 $valb$ 之前已经求出来了。
- $val$：由于已经求出了两个儿子的 $val$，而合法的 $val$ 需要满足 $a<b$，所以只需要考虑跨子树的贡献。显然这个贡献为左儿子的 $vala$ 加上右儿子的 $valb$。

细节部分需要注意 $val$ 的跨子树贡献不为 $0$ 当且仅当左儿子的 $vala$ 和右儿子的 $valb$ 均不为 $0$，即存在对应的元素。

时间复杂度 $O(n\log n)$，可以通过此题。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5,M=20;
class ST
{
    private:
        int lg2[N],f[N][M];
    public:
        void init(int n,int*a)
        {
            for(int i=2;i<N;i++)lg2[i]=lg2[i>>1]+1;
            for(int i=1;i<=n;i++)f[i][0]=a[i];
            for(int i=1;i<M;i++)
            for(int j=1;j+(1<<i)-1<=n;j++)
                f[j][i]=max(f[j][i-1],f[j+(1<<(i-1))][i-1]);
        }
        int query(int l,int r)
        {
            if(l>r)return 0;
            int t=lg2[r-l+1];
            return max(f[l][t],f[r-(1<<t)+1][t]);
        }
}st;
class SegmentTree
{
    private:
        struct nodes{int val,vala,valb,ls,rs;}node[N*40];
        int sta[N],top,tot;
        int GetNew(){return(top?sta[top--]:++tot);}
        void del(int&u){sta[++top]=u,node[u]={0,0,0,0};}
        int GetVal(int u){return(u?node[u].val:0);}
        int GetVala(int u){return(u?node[u].vala:0);}
        int GetValb(int u,int l,int r){return(u?node[u].valb:st.query(l,r));}
        void PushUp(int u,int l,int r)
        {
            if(!u)return;
            int mid=(l+r)>>1;
            node[u].val=max(GetVal(node[u].ls),GetVal(node[u].rs));
            if(GetVala(node[u].ls)&&GetValb(node[u].rs,mid+1,r))node[u].val=max(node[u].val,GetVala(node[u].ls)+GetValb(node[u].rs,mid+1,r));
            node[u].vala=max(GetVala(node[u].ls),GetVala(node[u].rs));
            node[u].valb=max(GetValb(node[u].ls,l,mid),GetValb(node[u].rs,mid+1,r));
        }
    public:
        int rt[N];
        void update(int&u,int l,int r,int x,int k)
        {
            if(!u)u=GetNew();
            if(l==r)node[u].vala=k;
            else
            {
                int mid=(l+r)>>1;
                if(x<=mid)update(node[u].ls,l,mid,x,k);
                else update(node[u].rs,mid+1,r,x,k);
                PushUp(u,l,r);
            }
        }
        void merge(int&u,int&v,int l,int r)
        {
            if(!v)return;
            if(!u){u=v;return;}
            int mid=(l+r)>>1;
            merge(node[u].ls,node[v].ls,l,mid),merge(node[u].rs,node[v].rs,mid+1,r);
            PushUp(u,l,r);
        }
        int query(int u){return GetVal(u);}
}tree;
class DSU
{
    public:
        int fa[N];
        void init(){for(int i=1;i<N;i++)fa[i]=i;}
        int find(int x){return(fa[x]==x?x:find(fa[x]));}
}dsu;
int a[N],b[N];
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int cid,n,typ;
    cin>>cid>>n>>typ;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=n;i++)cin>>b[i];
    st.init(n,b),dsu.init();
    for(int i=1;i<=n;i++)tree.update(tree.rt[i],1,n,i,a[i]);
    for(int i=1,x,y,lst=0;i<n;i++)
    {
        cin>>x>>y,x^=typ*lst,y^=typ*lst;
        x=dsu.find(x),y=dsu.find(y);
        dsu.fa[y]=x;
        tree.merge(tree.rt[x],tree.rt[y],1,n);
        cout<<(lst=tree.query(tree.rt[x]))<<'\n';
    }
    return 0;
}
```
