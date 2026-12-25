~~话说是因为不能降绿给的紫吗……~~    

# P4585 [FJOI2015] 最小路径覆盖问题 题解

## 题目大意
给定一张 $n$ 个点、$m$ 条边的无向图，边有边权。要求找出**恰好经过 $k$ 个节点**的路径中**边权和最大**的路径，并统计这样的路径数量。
路径必须在以 $1$ 为根的最短路径树上，且遍历顺序满足字典序最小。

## 解法总览
本题分为两个核心步骤：
1. **构建字典序最小的最短路树**。
2. **点分治统计合法路径**。

时间复杂度：$O(m\log n + n\log n)$，可通过 $n \le 3\times 10^4$。

## 一、最短路树构建（字典序）
### 1. 为什么需要最短路树
题目要求路径必须是最短路径构成的树结构，因此不能直接在原图上统计，必须先构建以 $1$ 为根的最短路树。

### 2. 字典序建图规则
- 将所有边按**起点降序，起点相同则终点降序**排序；
- 按该顺序建图后跑 Dijkstra，保证优先选择字典序更小的路径；
- 仅保留满足 $dist_u+w=dist_v$ 的边，形成最短路树。

### 3. 正确性证明
Dijkstra 贪心选择最短路径，配合边降序插入邻接表，相等最短路下优先选择字典序更小的路径，最终得到**字典序最小的最短路树**。

## 二、点分治算法
### 1. 适用场景
树上统计**路径节点数固定**、**求最优值+计数**类问题，点分治可做到 $O(n\log n)$。

### 2. 状态设计
- $deep_x$：以分治中心为根，$x$ 的深度（节点个数）。
- $dis_x$：分治中心到 $x$ 的路径权值和。
- $f_{i,0}$：已遍历子树中，深度为 $i$ 的路径最大权值。
- $f_{i,1}$：已遍历子树中，对应最大权值的路径条数。
- $g_{i,0}$：当前子树，深度为 $i$ 的路径最大权值。
- $g_{i,1}$：当前子树，对应最大权值的路径条数。

### 3. 核心公式
路径恰好 $k$ 个节点 $\iff deep_x+deep_y=k$。

合并答案：
$$
ans_1 \gets \max(ans_1,f_{k-i-1,0}+g_{i,0})
$$
$$
ans_2 \gets ans_2+f_{k-i-1,1} \times g_{i,1}
$$

### 4. 点分治流程
1. 找当前树的重心作为分治中心；
2. 遍历子树，维护 $f$ 和 $g$ 数组并统计跨重心合法路径；
3. 标记重心，递归处理子树。

~~绝对不会告诉你因为双向边没开二倍 T 飞了一页。~~

:::info[代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
 
int n,m,k,sum,root,cnt,ans1,ans2;
int head1[30303],nxt1[121212],to1[121212],val1[121212],tot1;
int head2[30303],nxt2[121212],to2[121212],val2[121212],tot2;
int deep[30303],dis[30303],f[30303][2],g[30303][2],dp[30303],size[30303],v[30303];
int ff[30303],vv[30303],val[30303],fa[30303],mx,mxdeep;
struct asdf
{
    int x,y,z;
}t[60606];
int cmp(asdf x,asdf y)
{
    if(x.x==y.x)return x.y>y.y;
    return x.x>y.x;
}
 
void add1(int x,int y,int z)
{
    to1[++tot1]=y;
    nxt1[tot1]=head1[x];
    head1[x]=tot1;
    val1[tot1]=z;
}
void add2(int x,int y,int z)
{
    to2[++tot2]=y;
    nxt2[tot2]=head2[x];
    head2[x]=tot2;
    val2[tot2]=z;
}
 
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
 
void dijk(int xx)
{
    ff[xx]=0;
    q.push(make_pair(0,xx));
    while(!q.empty())
    {
        int a=q.top().first,x=q.top().second;
        q.pop();
        for(int i=head2[x];i;i=nxt2[i])
        {
            int y=to2[i];
            if(ff[y]>a+val2[i])
            {
                ff[y]=a+val2[i];
                val[y]=val2[i],fa[y]=x;
                q.push(make_pair(ff[y],y));
            }
        }
    }
}
 
void build(int x)
{
    vv[x]=1;
    for(int i=head2[x];i;i=nxt2[i])
    {
        int y=to2[i];
        if(vv[y]||ff[x]+val2[i]!=ff[y])continue;
        add1(x,y,val2[i]);add1(y,x,val2[i]);
        build(y);
    }
}
 
void getroot(int x,int fa)
{
    size[x]=1,dp[x]=0;
    for(int i=head1[x];i;i=nxt1[i])
    {
        int y=to1[i];
        if(y==fa||v[y])continue;
        getroot(y,x);
        size[x]+=size[y];
        dp[x]=max(dp[x],size[y]);
    }
    dp[x]=max(dp[x],sum-size[x]);
    if(dp[x]<dp[root])root=x;
}
 
void getdis(int x,int fa)
{
    deep[x]=deep[fa]+1;
    mxdeep=max(mxdeep,deep[x]);
    if(g[deep[x]][0]<dis[x])
        g[deep[x]][0]=dis[x],g[deep[x]][1]=1;
    else if(g[deep[x]][0]==dis[x])
        g[deep[x]][1]++;
    for(int i=head1[x];i;i=nxt1[i])
    {
        int y=to1[i];
        if(y==fa||v[y])continue;
        dis[y]=dis[x]+val1[i];
        getdis(y,x);
    }
}
 
void solve(int x)
{
    deep[x]=dis[x]=mx=0;f[0][1]=1;
    for(int i=head1[x];i;i=nxt1[i])
    {
        int y=to1[i];
        if(v[y])continue;
        dis[y]=val1[i];
        mxdeep=0;
        getdis(y,x);
        mx=max(mx,mxdeep);
        for(int i=1;i<k;i++)
        {
            if(ans1<f[k-i-1][0]+g[i][0])
                ans1=f[k-i-1][0]+g[i][0],ans2=f[k-i-1][1]*g[i][1];
            else if(ans1==f[k-i-1][0]+g[i][0])
                ans2+=f[k-i-1][1]*g[i][1];
        }
        for(int i=1;i<k;i++)
        {
            if(f[i][0]<g[i][0])f[i][0]=g[i][0],f[i][1]=g[i][1];
            else if(f[i][0]==g[i][0])f[i][1]+=g[i][1];
            g[i][0]=g[i][1]=0;
        }
    }
    for(int i=1;i<=mx;i++)f[i][0]=f[i][1]=0;
}
 
void divide(int x)
{
    v[x]=1;
    solve(x);
    for(int i=head1[x];i;i=nxt1[i])
    {
        int y=to1[i];
        if(v[y])continue;
        root=0;
        dp[0]=sum=size[y];
        getroot(y,0);
        getroot(root,0);
        divide(root);
    }
}
 
int main()
{
    cin>>n>>m>>k;
    for(int i=1;i<=m;i++)scanf("%d%d%d",&t[i].x,&t[i].y,&t[i].z);
    sort(t+1,t+m+1,cmp);
    memset(ff,0x3f,sizeof ff);
    for(int i=1;i<=m;i++)add2(t[i].x,t[i].y,t[i].z),add2(t[i].y,t[i].x,t[i].z);
    dijk(1);
    build(1);
    dp[0]=sum=n;
    getroot(1,0);
    getroot(root,0);
    divide(root);
    cout<<ans1<<" "<<ans2<<endl;
    return 0;
}
```
:::
