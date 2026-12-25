一开始觉得这题还挺简单的，直到看到这篇帖子：<https://www.luogu.com.cn/discuss/998069>，然后就重构代码去了。在这里希望管理员能麻烦加强一下数据，谢谢！

**题目大意：** 给你一张图，让你从中选 $n-1$ 条边使得总边权尽可能的小，同时你也可以对任意一条边，把它的边权减掉 $D$（但不会超过 0），请问最小边权和是多少。

看到 $n-1$ 条边，还要边权和最小，很容易想到最小生成树。所以上来直接跑一遍 kruskal。

在 kruskal 排序中，因为我们要在保证边权和最小的情况下让总天数尽可能的少，所以在对边权排序是要尽可能的用最开始我们用过的边。

接下来就是修改边权这个操作了：要让边权和尽可能的小，我们肯定要尽可能的换树中边权更大的边，多大呢？直接选最大的边来换。

因此这个问题就变成了这样：我们要从最开始用过的边中选择一条边让边权减掉 `D` 之后替换最长边（当然最后也必须形成一棵树）。那因为树上边权最大的边一定是 kruskal 算法中的最后一条边，所以我们其实可以先建 $n-2$ 条边，最后一条边暴力枚举出来。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
#define INF 0x3f3f3f3f
code by plh;
struct edge{
    int st,ed,s,id;
}a[200006];
int n,m,d,fa[100006],b[200006],bb[200006];
int find(int x)
{
    return fa[x]=(fa[x]==x?fa[x]:find(fa[x]));
}
void merge(int x,int y)
{
    int fx=find(x);
    int fy=find(y);
    fa[fy]=fx;
}
void kruskal()
{
    for(int i=1;i<=n;i++)
    {
        fa[i]=i;
    }
    sort(a+1,a+m+1,[&](edge x,edge y)
    {
        return x.s<y.s||x.s==y.s&&b[x.id]<b[y.id];
    });
    for(int i=1,cnt=0;i<=m&&cnt<n-2;i++)
    {
        if(find(a[i].st)!=find(a[i].ed))
        {
            bb[a[i].id]=1;
            merge(a[i].st,a[i].ed);
            cnt++;
        }
    }
}
signed main()
{
    memset(b,INF,sizeof(b));
    memset(bb,INF,sizeof(bb));
    cin>>n>>m>>d;
    for(int i=1;i<=m;i++)
    {
        cin>>a[i].st>>a[i].ed>>a[i].s;
        a[i].id=i;
        if(i<n)
        {
            b[i]=1;
        }
    }
    kruskal();
    int ans=0;
    for(int i=1;i<=m;i++)
    {
        a[i].s=max(a[i].s-d,0ll);
    }
    sort(a+1,a+m+1,[&](edge x,edge y)
    {
        return x.s<y.s||x.s==y.s&&b[x.id]<b[y.id];
    });
    for(int i=1;i<=m;i++)
    {
        if(find(a[i].st)==find(a[i].ed))
        {
            continue;
        }
        merge(a[i].st,a[i].ed);
        bb[a[i].id]=1;
        break;
    }
    for(int i=1;i<=m;i++)
    {
        if(b[i]!=bb[i])
        {
            ans++;
        }
    }
    cout<<ans/2;
    return 0;
}
```

这份代码其实能过，但是正如我开头写的：这份代码有问题！甚至我们上面的思路中也有一步有很大的问题。

主要原因就在于：如果我们构的这棵最小生成树中最长边有很多条，那你要换哪条呢？就像那篇帖子里面给的数据一样，如果你只删最后一条边，那不一定是最优，因此我们要把所有**先开始没用过的后来又用了且边权是最大**的所有边都删掉，然后再按照我们上面的做法：排序，看看最先连起来的是哪条边。最后输出答案。

正确代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
#define INF 0x3f3f3f3f
code by plh;
struct edge{
    int st,ed,s,id;
}a[200006],c[200006];
int n,m,d,num,fa[100006],b[200006],bb[200006];
int find(int x)
{
    return fa[x]=(fa[x]==x?fa[x]:find(fa[x]));
}
void merge(int x,int y)
{
    int fx=find(x);
    int fy=find(y);
    fa[fy]=fx;
}
void kruskal()
{
    for(int i=1;i<=n;i++)
    {
        fa[i]=i;
    }
    sort(a+1,a+m+1,[&](edge x,edge y)
    {
        return x.s<y.s||x.s==y.s&&b[x.id]<b[y.id];
    });
    for(int i=1,cnt=0;i<=m&&cnt<n-1-num;i++)
    {
        if(find(a[i].st)!=find(a[i].ed))
        {
            bb[a[i].id]=1;
            merge(a[i].st,a[i].ed);
            cnt++;
        }
    }
}
signed main()
{
    memset(b,INF,sizeof(b));
    memset(bb,INF,sizeof(bb));
    cin>>n>>m>>d;
    for(int i=1;i<=m;i++)
    {
        cin>>a[i].st>>a[i].ed>>a[i].s;
        a[i].id=i;
        c[i]=a[i];
        if(i<n)
        {
            b[i]=1;
        }
    }
    kruskal();
    int mx=0;
    for(int i=1;i<=m;i++)
    {
        if(bb[i]==1&&c[i].s>mx)
        {
            mx=c[i].s;
        }
    }
    for(int i=1;i<=m;i++)
    {
        if(b[i]!=1&&bb[i]==1&&c[i].s==mx)
        {
            num++;
        }
    }
    int ans=0;
    for(int i=1;i<=m;i++)
    {
        if(b[i]!=bb[i])
        {
            ans++;
        }
    }
    ans/=2;
    memset(bb,INF,sizeof(bb));
    kruskal();//重构树
    for(int i=1;i<=m;i++)
    {
        a[i].s=max(a[i].s-d,0ll);
    }
    sort(a+1,a+m+1,[&](edge x,edge y)
    {
        return x.s<y.s||x.s==y.s&&b[x.id]<b[y.id];
    });
    for(int i=1;i<=m;i++)
    {
        if(find(a[i].st)==find(a[i].ed))
        {
            continue;
        }
        if(b[a[i].id]==1)
        {
            ans--;
        }
        break;
    }
    cout<<ans;
    return 0;
}
```
