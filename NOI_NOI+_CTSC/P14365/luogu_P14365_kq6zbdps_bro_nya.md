# P14365 [JOISC 2018] 高速公路建设 题解

**题目链接：** [P14365 Construction of Highway](https://www.luogu.com.cn/problem/P14365)

2025.11.18 upd：规范了数学公式的逻辑与表述和标点问题，管理员辛苦了。

相信大家**珂朵莉树**和**重链剖分**模板都已经学会了叭。

## 题意

给定一棵以 $1$ 为根的点权树，每次询问连接一条边 $(u, v)$，求从根到 $u$ 路径上的**逆序对数量**并把路径点权**推平**成 $v$ 的点权。

## 分析

很容易想到：**树链剖分（树上路径信息）、珂朵莉树（区间推平）、树状数组（求逆序对）**。

树上加边的操作导致不好动态维护查询，所以我们**先建好树**，进行树剖，再处理答案。

解释一下**逆序对**是怎么来的：

由于 dfn 序（深搜搜出来的节点第一次被访问的顺序）的性质，从根节点到树中任意节点的路径，路径上的 **dfn 序递增**。所以当且仅当：$dfn_i < dfn_j \land w_i>w_j$ 时对答案产生贡献（记节点 $i$ 的点权为 $w_i$），这就是逆序对的两个元素来源。

来重述一下本题目操作过程：

1.  离线建树，两次 dfs 树剖，并建立珂朵莉树。
2.  依次处理询问 $(u, v)$：
    - 查询根节点到 $u$ 的逆序对数量：
        - 标准的路径查询中，可以选择直接取出路径上所有的颜色段，扔到一个 vector 里（请读者仔细思考跳链和查询取出节点的顺序，代码中会有解释）。
        - 然后使用树状数组维护逆序对的数量，注意：每一个颜色段可能有多个元素，查询的时候**记得做乘法**。（这里并不难想，不做展开）
    - 推平根节点到节点 $u$ 的路径，与模板操作相同，把线段树区间求改改为区间推平就好了，不多赘述。

算法均摊复杂度 $O(n\log^2n)$。

本题基本结束了，不过还有些小细节需要注意。

## 细节处理

有以下三点需要注意：

- 点权值域较大，且我们只关注相对大小关系，为了方便求逆序对，我们进行离散化。
- 珂朵莉树记得建树，把所有的节点单独作为一个区间。
- 不要 `#define int long long`，这题不会爆 `long long`，不然你会收获 [this](https://www.luogu.com.cn/record/247041161)。

## 小技巧

- 如果你思考不清楚树剖的过程，你完全可以以颜色段左端点的 dfn 序作为关键字 **sort** 整个 vector。虽然会比较慢。tmp 数组装的是取出路径上的节点，query 是从珂朵莉树上取出一段区间的节点的函数。

    ```cpp
    inline int qryip(int u,int v)
    {
        int res=0;
        vector<node>tmp;
        while(top[u]!=top[v])
        {
            if(dep[top[u]]<dep[top[v]])swap(u,v);
            query(dfn[top[u]],dfn[u],tmp);
            u=fa[top[u]];
        }
        if(dep[u]>dep[v])swap(u,v);
        query(dfn[u],dfn[v],tmp);
        sort(tmp.begin(),tmp.end());//这里
        ······
    }
    ```

    虽然可以偷懒，但是还是建议大家好好思考树剖跳链的顺序。

- 珂朵莉树推平的时候**合并散块**的操作大多数情况下可以优化时间，但是本题作用并不明显。因为值域太大了，合并散块一般无法找到相同的颜色段，反而增加了常数。

- 树状数组每次计算逆序对都要清空，开销太大，怎么办呢？我们可以记录一个时间戳，就暂且叫它 dfn 吧（和树剖那个不是同一个东西），另外再记录一下当前时间 now，查询时**时间匹配**才会产生贡献，更新的时候**时间不匹配**就清空。

    ```cpp
    int curtime;
    struct Fen
    {
        int c[N<<1],dfn[N<<1],now;
        int lb(int x){return x&(-x);};
        inline void update(int x,int k)
        {
            while(x<=LIM)
            {
                if(dfn[x]!=now)c[x]=0,dfn[x]=now;//这里
                c[x]+=k;
                x+=lb(x);
            }
        }
        inline int query(int x)
        {
            int res=0;
            while(x)
            {
                if(dfn[x]==now)res+=c[x];//这里
                x-=lb(x);
            }return res;
        }
    }fen;
    ```

- 本题显然也需要快读快写，关流速度还是慢了些。

## Code

```cpp
#include <bits/stdc++.h>
#define N 100005
// #define int long long //Don't do this
using namespace std;
namespace IO {char Is[(1<<21)+10],Os[(1<<21)+10];int Ipt,Opt;char gc() {if(Ipt==1<<21)Ipt=0;if(!Ipt)Is[fread(Is,1,1<<21,stdin)]=0;return Is[Ipt++];}void flush() {fwrite(Os,1,Opt,stdout);Opt=0;}void pc(char x) {if(Opt==1<<21)flush();Os[Opt++]=x;}int read() {int x=0,f=1;char ch=gc();while(ch<'0'||ch>'9') {if(ch=='-')f=-1;ch=gc();}while(ch<='9'&&ch>='0')x=(x<<3)+(x<<1)+ch-'0',ch=gc();return x*f;}int t[100];void write(int x) {if(x<0)pc('-'),x=-x;if(!x) {pc('0');return;}int len=0;while(x)t[++len]=x%10,x/=10;for(int i=len;i>=1;--i)pc(t[i]+48);}}
using namespace IO;
int n,LIM,b[N];
struct tasks//建边的任务
{
    int u,v;
}ta[N];
//------------------树状数组------------------
int curtime;
struct Fen
{
    int c[N<<1],dfn[N<<1],now;
    int lb(int x){return x&(-x);};//lowbit
    inline void update(int x,int k)//修改
    {
        while(x<=LIM)
        {
            if(dfn[x]!=now)c[x]=0,dfn[x]=now;
            c[x]+=k;
            x+=lb(x);
        }
    }
    inline int query(int x)//查询
    {
        int res=0;
        while(x)
        {
            if(dfn[x]==now)res+=c[x];
            x-=lb(x);
        }return res;
    }
}fen;

//------------------珂朵莉树------------------
struct node
{
    int l,r;
    mutable int v;
    bool operator <(const node x)const{
        return l<x.l;
    }
};
set<node>cht;
inline auto split(int p)//分裂区间
{
    auto it=cht.lower_bound({p,0,0});
    if(it!=cht.end() && it->l==p)return it;
    it--;
    int l=it->l,r=it->r,v=it->v;
    cht.erase(it);
    cht.insert({l,p-1,v});
    return cht.insert({p,r,v}).first;
}
inline void push(int l,int r,int v)//区间推平
{
    auto itr=split(r+1),itl=split(l);
    cht.erase(itl,itr);
    cht.insert({l,r,v});
}
//我们取出的每一段区间节点的左端点都是区间内递增，但是每次取出的区间内左端点都会严格小于之前取出过的区间内的左端点。
//所以顺序取出的节点，就倒序放入路径数组
//所有查询结束之后再翻转路径数组，就是 dfn 由小到大的顺序了
inline void query(int l,int r,vector<node> &res)//取出路径
{
    auto itr=split(r+1),itl=split(l);
    vector<node>tmp;
    for(auto it=itl;it!=itr;it++)tmp.emplace_back(*it);
    for(int i=tmp.size()-1;i>=0;i--)res.emplace_back(tmp[i]);
}

//------------------树链剖分------------------
vector<int>g[N];
int fa[N],son[N],siz[N],dep[N],top[N],dfn[N],w[N],cnt;
void Elysia(int p,int fat)//第一次 dfs
{
    fa[p]=fat;
    siz[p]=1;
    dep[p]=1+dep[fat];
    for(int v:g[p])
    {
        if(v==fat)continue;
        Elysia(v,p);
        siz[p]+=siz[v];
        if(siz[v]>siz[son[p]])son[p]=v;
    }
}
void Cyrene(int p,int tp)//第二次 dfs
{
    dfn[p]=++cnt;
    top[p]=tp;
    if(!son[p])return;
    Cyrene(son[p],tp);
    for(int v:g[p])
    {
        if(v==fa[p] || v==son[p])continue;
        Cyrene(v,v);
    }
}
inline void updip(int u,int v,int k)//update in path 路径上修改
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]<dep[top[v]])swap(u,v);
        push(dfn[top[u]],dfn[u],k);
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])swap(u,v);
    push(dfn[u],dfn[v],k);
}
inline int qryip(int u,int v)//query in path 路径上查询
{
    int res=0;
    vector<node>tmp;//路径缓存
    while(top[u]!=top[v])
    {
        if(dep[top[u]]<dep[top[v]])swap(u,v);
        query(dfn[top[u]],dfn[u],tmp);
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])swap(u,v);
    query(dfn[u],dfn[v],tmp);
    reverse(tmp.begin(),tmp.end());//翻转路径

    fen.now=++curtime;
    //for(node i:tmp)
    for(auto [l,r,v]:tmp)//结构化绑定 CCF 不让用
    {
        int len=r-l+1;//当前元素个数
        res+=len*(fen.query(LIM)-fen.query(v));//这里需要用乘法原理计算一下逆序对总个数
        fen.update(v,len);
    }
    return res;
}
signed main()
{
    
	//输入 + 离散化点权
    n=read();
    for(int i=1;i<=n;i++)w[i]=read(),b[i]=w[i];
    sort(b+1,b+1+n);
    LIM=unique(b+1,b+1+n)-b-1;//LIM 是元素离散化后的值域
    for(int i=1;i<=n;i++)w[i]=lower_bound(b+1,b+1+LIM,w[i])-b; 
    
    //离线建树
    for(int i=1,u,v;i<n;i++)
    {
        u=read(),v=read();
        g[u].push_back(v);
        g[v].push_back(u);
        ta[i]={u,v};
    }
    
	//树剖 + 初始化珂朵莉树节点
    Elysia(1,0);
    Cyrene(1,1);
    for(int i=1;i<=n;i++)cht.insert({dfn[i],dfn[i],w[i]});
	
    //处理查询
    for(int i=1;i<n;i++)
    {
        write(qryip(1,ta[i].u));
        updip(1,ta[i].u,w[ta[i].v]);
        pc('\n');
    }
    
    //我的快读需要冲缓冲区 QWQ
    flush();
    return 0;
}
