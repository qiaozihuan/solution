# 题目大意

构造一个边权和最小 $n$ 个点 $m$ 条边的无向连通图，其中任意 $u,v$ 间存在一条边权为 $a_u\times a_v$ 的边。

# 题目分析

先考虑满足构造出的图的连通性，可以按照构造图的一般方式：先构造一棵树，再任意添加 $m-n+1$ 条边。

对于此题，为满足权值和最小，先构造出一棵**最小生成树**，再添加 $m-n+1$ 条权值最小且不在最小生成树上的边就是最终答案。
# 构造最小生成树

现将所有点按点权排序，为每个节点选择一个连边的对象，由于题目中有负权边，可以分情况讨论。

1. 都是负数，都连向最大的点。
2. 都是正数，都连向最小的点。
3. 有正有负，正的连负数最小，负的连正数最大。

特别地，对于 $0$ 归到连最大的一类
，防止出现连成自环的情况。

# 多路归并优先队列

保证了最终图的连通性后，就要取出剩下的 $m-n+1$ 条边了，这种总方案很多但对于一个固定的 $i$ 其决策满足单调性的问题可以使用多路归并优先队列解决。

具体地，我们使用一个优先队列维护决策集合，一开始，现将对于每个点的最优决策加入堆中。

![](https://cdn.luogu.com.cn/upload/image_hosting/1nam42ho.png)

如上图就代表了对于每个点的单调性决策集合，我们取出边权最小的决策，如果这条边没有被使用过就更新答案，并且将指针向后移动一个，将对于该点的次优决策加入优先队列。

![](https://cdn.luogu.com.cn/upload/image_hosting/kg0xrz1g.png)

就这样重复 $m-n+1$ 次就构造出了题目要求的图，注意此时仍要分正负性进行讨论。

# Code


```cpp
#include <bits/stdc++.h>
#define int long long
#define umap unordered_map
#define vint vector<int>
#define ll long long
#define pii pair<int,int>
#define all(x) x.begin(),x.end()
#define ull unsigned long long
#define uint unsigned int
#define rg register
#define il inline
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define sqr(x) ((x)*(x))
using namespace std;
const int INF=0x3f3f3f3f;
inline int read()
{
    int w=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        w=(w<<1)+(w<<3)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(int x)
{
    if(x<0)
    {
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

const int N=1e6+10,M=1e6+10;
int n,m;
struct vertex
{
    int a,id;
    bool operator <(const vertex &b)const
    {
        return a<b.a;
    }
}ver[N];
int res=0;
unordered_map<int,int> book;
int to(pii a)
{
    return a.first|(a.second<<32);
}
pii my_mp(int x,int y)
{
    return make_pair(min(x,y),max(x,y));
}
vint G[N];
void print()
{
    for(int u=1;u<=n;++u)
    {
        for(int v:G[u]) printf("%lld %lld\n",u,v);
    }
}
struct node
{
    vertex now;//现在的信息
    int id,p,len;//id u的标号 p v的标号 len 长度
    node(vertex now={0,0},int id=0,int p=0,int len=INF):now(now),id(id),p(p),len(len){}
    bool operator <(const node &b)const
    {
        return len>b.len;
    }
};
priority_queue<node> Q;
signed main()
{
    #ifndef ONLINE_JUDGE
    //freopen("in.txt","r",stdin);
    #endif
    cin>>n>>m;
    for(int i=1;i<=n;++i) ver[i].a=read(),ver[i].id=i;
    sort(ver+1,ver+n+1);
    if(ver[n].a<0)
    {
        for(int i=1;i<n;++i)
        {
            res+=ver[i].a*ver[n].a;
            G[ver[i].id].push_back(ver[n].id);
            book[to(my_mp(i,n))]=1;
        }
    }
    else if(ver[1].a>0)
    {
        for(int i=2;i<=n;++i)
        {
            res+=ver[i].a*ver[1].a;
            G[ver[i].id].push_back(ver[1].id);
            book[to(my_mp(1,i))];
        } 
    }
    else
    {
        // cout<<1<<endl;
        for(int i=1;i<n;++i)
        {
            // cout<<ver[i].a;
            if(ver[i].a<0)
            {
                // cout<<" "<<ver[n].a<<endl;
                res+=ver[i].a*ver[n].a;
                G[ver[i].id].push_back(ver[n].id);
                book[to(my_mp(i,n))]=1;
            }
            else if(ver[i].a>0)
            {
                res+=ver[i].a*ver[1].a;
                G[ver[i].id].push_back(ver[1].id);
                book[to(my_mp(1,i))]=1;
            }
            else
            {
                res+=ver[i].a*ver[n].a;
                G[ver[i].id].push_back(ver[n].id);
                book[to(my_mp(i,n))]=1;
            }
        }
    }
    if(m==n-1)
    {
        cout<<res<<endl;
        print();
        return 0;
    }
    int need=m-(n-1);
    for(int i=1;i<=n;++i)
    {
        if(ver[i].a>0)
        {
            Q.push(node(ver[i],i,1,ver[i].a*ver[1].a));
        }
        else if(ver[i].a<0)
        {
            Q.push(node(ver[i],i,n,ver[i].a*ver[n].a));
        }
        else
        {
            Q.push(node(ver[i],i,n,ver[i].a*ver[n].a));
        }
    }
    while(need)
    {
        auto temp=Q.top();
        Q.pop();
        int u=temp.id,v=temp.p,w=temp.len;
        // if(u==v) continue;
        if(book.find(to(my_mp(u,v)))!=book.end()||u==v)
        {
            if(temp.now.a>0)
            {
                ++v;
                if(v==n+1) continue;
                Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
            }
            else if(temp.now.a<0)
            {
                --v;
                if(v==0) continue;
                Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
            }
            else
            {
                --v;
                if(v==0) continue;
                Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
            }
            continue;
        }
        --need;
        res+=w;
        G[ver[u].id].push_back(ver[v].id);
        book[to(my_mp(u,v))]=1;
        if(temp.now.a>0)
        {
            ++v;
            if(v==n+1) continue;
            Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
        }
        else if(temp.now.a<0)
        {
            --v;
            if(v==0) continue;
            Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
        }
        else
        {
            --v;
            if(v==0) continue;
            Q.push(node(temp.now,u,v,temp.now.a*ver[v].a));
        }
    }
    cout<<res<<endl;
    print();
    #ifndef ONLINE_JUDGE
    fprintf(stderr,"%f\n",1.0*clock()/CLOCKS_PER_SEC);
    #endif
    return 0;
}
```

> $\text{Trick}$：判断一条边有没有被用过可以不用 `map<pair<int,int>,bool>`，可以将 `i|(j<<32)` 压入哈希表中做到 $\Theta(1)$ 时间的判断。

~~不会只有我不知道这个 trick 吧。~~
