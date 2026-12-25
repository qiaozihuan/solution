萌新刚学点分治，正好碰到这一题可以交题解。
# 思路
设 $sum_{l,r}$ 表示树上长度在 $l\sim r$ 之间的路径长度之和，则答案为 $sum_{L,R}$，可表示为 $sum_{1,R}-sum_{1,L-1}$。则题意变为求树上长度不超过 $k$ 的路径长度之和。

很容易想到点分治。对于当前选定的根，将他子树上所有点到他的距离存下来并排序，对排完序的数组做前缀和以求区间和。再用类似双指针（实际似乎是单指针？）的方法求 $\leq k$ 的路径的长度和。

但直接这么做答案是错的。如下图所示，当选定 A 为根时，这个做法会将路径 AB 和路径 AC 合并（如红线所示），而路径 BAC 不合法。

![](https://cdn.luogu.com.cn/upload/image_hosting/jxhe1vj6.png)

发现不合法的路径的两端点都在同一棵子树上，因此我们可以利用容斥的思想，先分别求出每棵子树内部点产生的贡献（他们都是非法的），将总贡献减去这些贡献就是答案。

对每棵子树上的点都要排一次序。使用一般的排序方法，总时间复杂度 $O(n log^2 n)$。需要排序的元素为路径长度，最长不超过树高，可以使用桶排序，将时间复杂度优化到 $O(n log n)$。

实现有点复杂，具体请看代码：
```
#include <bits/stdc++.h>
using namespace std;
#define N 1000005
#define ll long long
//答案会超过int范围

int n,L,R,vis[N],dis[N],sz[N],mx[N],tot,root,book[N];
ll sum[N],ans;
vector<int> a[N];
vector<int> q1,q2;

void bsort(vector<int> &q)//手写的桶排序
{
    int maxv=0;
    for(int i=0;i<q.size();i++)
    {
        book[q[i]]++;
        if(q[i]>maxv)
            maxv=q[i];
    }

    int j=0;
    for(int i=0;i<=maxv;i++)
        while(book[i])
        {
            q[j++]=i;
            book[i]--;
        }
}

void getG(int x,int fa)//找重心
{
    mx[x]=0;
    sz[x]=1;

    for(int i=0;i<a[x].size();i++)
    {
        int y=a[x][i];
        if(y==fa || vis[y])
            continue;
        
        getG(y,x);
        sz[x]+=sz[y];
        mx[x]=max(mx[x],sz[y]);
    }

    mx[x]=max(mx[x],tot-sz[x]);
    if(mx[x]<mx[root])
        root=x;
}

void getdis(int x,int fa)//算距离
{
    q1.push_back(dis[x]);

    for(int i=0;i<a[x].size();i++)
    {
        int y=a[x][i];
        if(y==fa || vis[y])
            continue;

        dis[y]=dis[x]+1;
        getdis(y,x);
    }
}

ll add(vector<int> &q,const int k)//双（单）指针求贡献
{
    ll now=0;

    int r=q.size()-1;
    for(int j=0;j<q.size();j++)//对于序列每一项，求能和他合并的区间[j,r]
    {
        while(r>=0 && q[j]+q[r]>k)
            r--;

        if(r<=j)
            break;
        now+=sum[r]-sum[j]+1ll*q[j]*(r-j);//不要忘记加上q[j]
    }

    return now;
}

void _count(int x)//对每个根统计
{
    q2.clear();
    q2.push_back(0);//加上0表示根到某个点的路径

    for(int i=0;i<a[x].size();i++)
    {
        int y=a[x][i];
        if(vis[y])
            continue;

        dis[y]=1;
        q1.clear();
        getdis(y,x);

        bsort(q1);//这里也可以直接用sort，不会慢很多
        for(int j=0;j<q1.size();j++)//前缀和
        {
            sum[j]=q1[j];
            if(j)
                sum[j]+=sum[j-1];
        }

        ans-=add(q1,R)-add(q1,L-1);//减去同一棵子树上的贡献
        for(int j=0;j<q1.size();j++)
            q2.push_back(q1[j]);
    }

    bsort(q2);
    for(int j=0;j<q2.size();j++)
    {
        sum[j]=q2[j];
        if(j)
            sum[j]+=sum[j-1];
    }

    ans+=add(q2,R)-add(q2,L-1);//总贡献
}

void solve(int x)
{
    vis[x]=1;
    _count(x);

    for(int i=0;i<a[x].size();i++)
    {
        int y=a[x][i];
        if(vis[y])
            continue;
        
        tot=sz[y];
        root=0;
         getG(y,x);
         solve(root);
    }
}

int main( void )
{
    scanf("%d%d%d",&n,&L,&R);
    for(int i=2;i<=n;i++)
    {
        int x;
        scanf("%d",&x);
        a[x].push_back(i);
        a[i].push_back(x);
    }

    mx[0]=1e9;
    tot=n;
    getG(1,0);
    solve(root);

    printf("%lld",ans);

    return 0;
}
```
