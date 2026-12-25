# 思路分析
本题题目中询问次数 $1 \le t \le 300000$，显然可以离散化坐标，又因为本题需要维护**最大值的乘积**，于是可以想到分开维护。

对于移动操作，可以开 $N+M$ 颗平衡树，每个节点代表一只鸟，再使用懒标记维护最大士气值与最大团结值即可。

# 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,w[30005],a[300005],b[300005],x[30005],y[30005],v[300005],rt[330005],cnt[330005],tot;
long long ans[30005];
struct Node
{
    int ls,rs,val,maa,mab,siz,fa,taga,tagb,id;
    //maa 最大士气 mab 最大团结 taga 士气懒标记 tagb 团结懒标记
}tmp;
vector<Node> tr[330005];
void update(int s,int x)
{
    tr[s][x].siz=tr[s][tr[s][x].ls].siz+tr[s][tr[s][x].rs].siz+1;
}
void pushdown(int s,int x)
{
    //更新
    if (tr[s][x].taga)
    {
        tr[s][tr[s][x].ls].maa=max(tr[s][tr[s][x].ls].maa,tr[s][x].taga);
        tr[s][tr[s][x].rs].maa=max(tr[s][tr[s][x].rs].maa,tr[s][x].taga);
        tr[s][tr[s][x].ls].taga=max(tr[s][tr[s][x].ls].taga,tr[s][x].taga);
        tr[s][tr[s][x].rs].taga=max(tr[s][tr[s][x].rs].taga,tr[s][x].taga);
        tr[s][x].taga=0;
    }
    if (tr[s][x].tagb)
    {
        tr[s][tr[s][x].ls].mab=max(tr[s][tr[s][x].ls].mab,tr[s][x].tagb);
        tr[s][tr[s][x].rs].mab=max(tr[s][tr[s][x].rs].mab,tr[s][x].tagb);
        tr[s][tr[s][x].ls].tagb=max(tr[s][tr[s][x].ls].tagb,tr[s][x].tagb);
        tr[s][tr[s][x].rs].tagb=max(tr[s][tr[s][x].rs].tagb,tr[s][x].tagb);
        tr[s][x].tagb=0;
    }
}
bool getson(int s,int x)
{
    return tr[s][tr[s][x].fa].rs==x;
}
void rotate(int s,int x)
{
    int fa=tr[s][x].fa;
    if (getson(s,x)==0)
    {
        if (getson(s,fa)==0)
            tr[s][tr[s][fa].fa].ls=x;
        else 
            tr[s][tr[s][fa].fa].rs=x;
        tr[s][x].fa=tr[s][fa].fa;
        tr[s][fa].fa=x;
        tr[s][fa].ls=tr[s][x].rs;
        tr[s][tr[s][x].rs].fa=fa;
        tr[s][x].rs=fa;
    }
    else 
    {
        if (getson(s,fa)==0)
            tr[s][tr[s][fa].fa].ls=x;
        else 
            tr[s][tr[s][fa].fa].rs=x;
        tr[s][x].fa=tr[s][fa].fa;
        tr[s][fa].fa=x;
        tr[s][fa].rs=tr[s][x].ls;
        tr[s][tr[s][x].ls].fa=fa;
        tr[s][x].ls=fa;
    }
    update(s,fa);
    update(s,x);
}
void splay(int s,int x,int y)
{
    if (!y)
        rt[s]=x;
    while (tr[s][x].fa!=y)
    {
        int fa=tr[s][x].fa,gfa=tr[s][tr[s][x].fa].fa;
        if (gfa!=y)
        {
            if (getson(s,fa)==getson(s,x))
                rotate(s,fa);
            else 
                rotate(s,x);
        }
        rotate(s,x);
    }
}
void ins(int s,int u,int x,int id,int maa,int mab,int fa)
{
    if (!u)
    {
        tr[s].push_back(tmp);
        tr[s][++cnt[s]].val=x;
        tr[s][cnt[s]].maa=maa;
        tr[s][cnt[s]].id=id;
        tr[s][cnt[s]].siz=1;
        tr[s][cnt[s]].fa=fa;
        if (x<tr[s][fa].val)
            tr[s][fa].ls=cnt[s];
        else 
            tr[s][fa].rs=cnt[s];
        if (cnt[s]==1)
            rt[s]=cnt[s];
        splay(s,cnt[s],0);
        tr[s][cnt[s]].mab=max(mab,tr[s][cnt[s]].siz-3);
        return ;
    }
    pushdown(s,u);
    if (x<tr[s][u].val)
        ins(s,tr[s][u].ls,x,id,maa,mab,u);
    else 
        ins(s,tr[s][u].rs,x,id,maa,mab,u);
    update(s,u);
}
int rk(int s,int x)
{
    int u=rt[s],sum=0,fa=0;
    while (u)
    {
        pushdown(s,u);
        if (tr[s][u].val<x)
        {
            sum+=tr[s][tr[s][u].ls].siz+1;
            fa=u;
            u=tr[s][u].rs;
        }
        else 
        {
            fa=u;
            u=tr[s][u].ls;
        }
    }
    splay(s,fa,0);
    return sum;
}
int kth(int s,int x,int d)
{
    pushdown(s,x);
    if (tr[s][tr[s][x].ls].siz+1==d)
    {
        splay(s,x,0);
        return x;
    }
    if (tr[s][tr[s][x].ls].siz+1>d)
        return kth(s,tr[s][x].ls,d);
    else 
        return kth(s,tr[s][x].rs,d-tr[s][tr[s][x].ls].siz-1);
}
pair<int,int> del(int s,int x)
{
    int t=rk(s,x);
    int l=kth(s,rt[s],t),r=kth(s,rt[s],t+2);
    splay(s,l,0);
    splay(s,r,l);
    pair<int,int> tmp;
    tmp.first=tr[s][tr[s][r].ls].maa;
    tmp.second=tr[s][tr[s][r].ls].mab;
    //记录之前的最大值
    tr[s][r].ls=0;
    update(s,r);
    update(s,l);
    return tmp;
}
void inorder(int s,int x)
{
    if (!x)
        return ;
    pushdown(s,x);
    ans[tr[s][x].id]=1ll*tr[s][x].maa*tr[s][x].mab;
    //下传标记并计算答案
    inorder(s,tr[s][x].ls);
    inorder(s,tr[s][x].rs);
}
map<pair<int,int>,int> mp;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    for (int i=1;i<=n;i++)
    {
        cin>>w[i]>>x[i]>>y[i];
        if (!mp[{x[i],y[i]}])
            mp[{x[i],y[i]}]=++tot;
    }
    cin>>m;
    for (int i=1;i<=m;i++)
    {
        cin>>v[i]>>a[i]>>b[i];
        if (!mp[{a[i],b[i]}])
            mp[{a[i],b[i]}]=++tot;
    }
    tmp.siz=tmp.fa=tmp.ls=tmp.rs=tmp.taga=tmp.tagb=tmp.val=tmp.maa=tmp.mab=tmp.id=0;
    for (int i=1;i<=tot;i++)
    {
        tr[i].push_back(tmp);
        ins(i,rt[i],-0x7f7f7f7f7f7f7f7f,0,0,0,0);
        ins(i,rt[i],0x7f7f7f7f7f7f7f7f,0,0,0,0);
    }
    for (int i=1;i<=n;i++)
        ins(mp[{x[i],y[i]}],rt[mp[{x[i],y[i]}]],w[i],i,0,0,0);
    for (int i=1;i<=tot;i++)
    {
        if (tr[i][rt[i]].siz<=2)
            continue;
        int a=kth(i,rt[i],tr[i][rt[i]].siz-1),b=kth(i,rt[i],tr[i][rt[i]].siz-2);
        splay(i,a,0);
        splay(i,b,a);
        tr[i][rt[i]].maa=max(tr[i][rt[i]].maa,tr[i][tr[i][rt[i]].ls].val);
        tr[i][rt[i]].mab=max(tr[i][rt[i]].mab,tr[i][rt[i]].siz-3);
        tr[i][rt[i]].taga=max(tr[i][rt[i]].taga,tr[i][rt[i]].val);
        tr[i][rt[i]].tagb=max(tr[i][rt[i]].tagb,tr[i][rt[i]].siz-3);
        // cerr<<tr[i][rt[i]].maa<<' '<<tr[i][rt[i]].mab<<' '<<tr[i][rt[i]].taga<<' '<<tr[i][rt[i]].tagb<<'\n';
    }
    for (int i=1;i<=m;i++)
    {
        int tmp=mp[{x[v[i]],y[v[i]]}];
        auto t=del(tmp,w[v[i]]);
        x[v[i]]=a[i];
        y[v[i]]=b[i];
        tmp=mp[{x[v[i]],y[v[i]]}];
        ins(tmp,rt[tmp],w[v[i]],v[i],t.first,t.second,0);
        int a=kth(tmp,rt[tmp],tr[tmp][rt[tmp]].siz-1),b=kth(tmp,rt[tmp],tr[tmp][rt[tmp]].siz-2);
        splay(tmp,a,0);
        splay(tmp,b,a);
        tr[tmp][rt[tmp]].maa=max(tr[tmp][rt[tmp]].maa,tr[tmp][tr[tmp][rt[tmp]].ls].val);
        tr[tmp][rt[tmp]].mab=max(tr[tmp][rt[tmp]].mab,tr[tmp][rt[tmp]].siz-3);
        tr[tmp][rt[tmp]].taga=max(tr[tmp][rt[tmp]].taga,tr[tmp][rt[tmp]].val);
        tr[tmp][rt[tmp]].tagb=max(tr[tmp][rt[tmp]].tagb,tr[tmp][rt[tmp]].siz-3);
        // cerr<<tmp<<' '<<tr[tmp][rt[tmp]].id<<' '<<tr[tmp][tr[tmp][rt[tmp]].ls].val<<' '<<tr[tmp][rt[tmp]].maa<<' '<<tr[tmp][rt[tmp]].mab<<' '<<tr[tmp][rt[tmp]].taga<<' '<<tr[tmp][rt[tmp]].tagb<<'\n';
    }
    for (int i=1;i<=tot;i++)
        inorder(i,rt[i]);
    for (int i=1;i<=n;i++)
        cout<<ans[i]<<'\n';
    return 0;
}
```

# 重点错误
1. 一开始需要更新士气与团结值。
2. 需要开 $M+N$ 个树。
3. 在 $ins$、$rk$、$kth$ 中都需要传递标记。
4. 记得开long long。
