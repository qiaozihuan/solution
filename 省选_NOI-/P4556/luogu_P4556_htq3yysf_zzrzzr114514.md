## 解题思路

下面记 $z$ 的最大可能值为 $V$。

看到一道题，我们首先考虑暴力。来写这一题的肯定会树上差分吧，那我们只需要在每一个节点上开一个数组记录每一个数值出现的次数，最后查询时将每一个物品加上子树中这个物品的数量并查询即可。若使用树剖 LCA，时间复杂度为 $O(m\log n+nV)$，空间复杂度为 $O(nV)$。

不难发现，时间和空间都有点炸，可以考虑使用动态开点线段树将空间优化至 $O(m \log V)$，那就该考虑两个线段树如何合并了。

记节点 $p$ 的左子节点为 $\operatorname{lc}(p)$，右子节点为 $\operatorname{rc}(p)$。假设我们要将节点 $b$ 合并至 $a$。若节点为叶子节点，直接将 $b$ 上的计数累加到 $a$ 上即可。如果 $a$ 没有左节点，直接使 $\operatorname{lc}(a) \gets\operatorname{lc}(b)$ ，否则递归合并左节点。右节点和左节点一样。

分析一下时间复杂度，对于一个同时存在于 $a$ 和 $b$ 中的节点，我们会递归进行，时间复杂度 $O(1)$，对于存在于其中一个树的节点，会直接赋值，时间复杂度 $O(1)$。都不在的节点不会被计算到，那么总合并次数为两棵线段树并集的节点数量。

现在分析所有操作的时间复杂度，由于总节点数为 $O(m \log V)$，那么总时间为 $O(m \log n + m \log V)$。

代码：

```cpp
#include <iostream>
#include <memory>
#include <vector>
using namespace std;

struct tree
{
    struct node
    {
        int val,cnt;
        // 为了安全，这里使用智能指针，效率可能偏低
        unique_ptr<node> lc;
        unique_ptr<node> rc;

        node():val(0),cnt(0),
               lc(nullptr),
               rc(nullptr){}
    };

    using ptr=unique_ptr<node>;

    ptr root;

    tree():root(nullptr){}

    static void pushup(const ptr& p)
    {
        int vl=p->lc?p->lc->val:0;
        int vr=p->rc?p->rc->val:0;
        int cl=p->lc?p->lc->cnt:0;
        int cr=p->rc?p->rc->cnt:0;
        if(cr>cl)
        {
            p->val=vr;
            p->cnt=cr;
        }
        else
        {
            p->val=vl;
            p->cnt=cl;
        }
        if(p->cnt==0) p->val=0;// 若没有任何物品，输出 0
    }

    static void merge(ptr& a,ptr b)
    {
        if(!b) return;
        if(!a)
        {
            a=std::move(b);
            return;
        }

        // 叶子节点直接权值相加
        if(!a->lc&&!a->rc&&!b->lc&&!b->rc)
        {
            a->cnt+=b->cnt;
            return;
        }

        // 左右节点递归操作
        if(b->lc) merge(a->lc,std::move(b->lc));
        if(b->rc) merge(a->rc,std::move(b->rc));
        pushup(a);
    }

    void merge(tree& x)
    {
        merge(root,std::move(x.root));
    }

    // 简单的单点修改
    static void upd(ptr& p,int l,int r,int x,int k)
    {
        if(!p) p=make_unique<node>();
        if(l==r)
        {
            p->val=x;
            p->cnt+=k;
            return;
        }
        int mid=(l+r)>>1;
        if(x<=mid) upd(p->lc,l,mid,x,k);
        else upd(p->rc,mid+1,r,x,k);
        pushup(p);
    }

    void upd(int x,int k)
    {
        upd(root,1,1e5,x,k);
    }

    // 查询最大值
    int query() const
    {
        return root?root->val:0;
    }
};

vector<tree> tr;
vector<vector<int>> gra;

// 下面是一个树剖 LCA，你可以选择自己喜欢的方式来求

vector<int> fa;
vector<int> dep;
vector<int> siz;
vector<int> son;
vector<int> top;

void dfs1(int u)
{
    for(int v:gra[u])
    {
        if(v==fa[u]) continue;

        fa[v]=u;
        dep[v]=dep[u]+1;
        dfs1(v);
        siz[u]+=siz[v];
        if(siz[v]>siz[son[u]])
        {
            son[u]=v;
        }
    }
}

void dfs2(int u)
{
    if(son[u])
    {
        top[son[u]]=top[u];
        dfs2(son[u]);
    }
    for(int v:gra[u])
    {
        if(v==fa[u]||v==son[u]) continue;
        top[v]=v;
        dfs2(v);
    }
}

int lca(int u,int v)
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        u=fa[top[u]];
    }
    return dep[u]<dep[v]?u:v;
}

vector<int> res;

// 求解部分
void dfs(int u)
{
    for(int v:gra[u])
    {
        if(v==fa[u]) continue;
        dfs(v);
        tr[u].merge(tr[v]);
    }
    res[u]=tr[u].query();
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin>>n>>m;
    tr.resize(n+1);
    gra.assign(n+1,{});

    fa.assign(n+1,0);
    dep.assign(n+1,0);
    siz.assign(n+1,1);
    son.assign(n+1,0);
    top.assign(n+1,0);

    for(int _=1;_<n;++_)
    {
        int u,v;
        cin>>u>>v;
        gra[u].emplace_back(v);
        gra[v].emplace_back(u);
    }

    dfs1(1);
    top[1]=1;
    dfs2(1);

    while(m--)
    {
        int u,v,w;
        cin>>u>>v>>w;
        int l=lca(u,v);
        tr[u].upd(w,1);
        tr[v].upd(w,1);
        tr[l].upd(w,-1);
        if(fa[l]) tr[fa[l]].upd(w,-1);
    }

    res.assign(n+1,0);

    dfs(1);
    for(int i=1;i<=n;++i)
    {
        cout<<res[i]<<'\n';
    }
}

```
