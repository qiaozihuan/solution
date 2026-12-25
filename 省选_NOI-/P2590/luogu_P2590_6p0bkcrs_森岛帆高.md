看起来像[树链剖分模板](https://www.luogu.org/problemnew/show/P3384)？~~我不会告诉你我交了五发才过。~~

还不会的出门左转先学，回来后会开心地发现好像维护的东西少了一些，但是得支持区间求$max$。考虑到是单点修改，我们可以使用还没人写过的树状数组实现滑稽。

**树状数组：**

简单来说就是用根据二进制位模拟的新数组来存储原数组的信息。

拿求和来做例子，对于第$x$个结点上的值$c[x]$，它等于$a[x-2^k+1]+...+a[x]$。因为每个数都可以转化为长度为$log_2$数值（差$1$可以忽略不计）的一个二进制数，意思也就是要保证$x-2^k+1>0$时$k$不会超过$log(x)$，那么时间法度就稳定在$log$级别。

![](https://cdn.luogu.com.cn/upload/pic/62111.png)

问题来了，如果我们修改了某个位置上的值，如何维护$c$数组？其实也很简单，只需要根据性质来逆推即可。每次回到该节点的父亲，然后一直向上爬并同时修改。这需要我们找出一个式子，下面是一段引用的推导证明（~~暴力模拟找规律可得！~~
>现在直接告诉你结论：
>>证明（可以跳过）：设$A'$为$A$的二进制反码，$i$的二进制表示成$A1B$，其中$A$不管，$B$为全$0$序列。那么$-i=A'0B'+1$。由于$B$为全$0$序列，那么$B'$就是全$1$序列，所以$-i=A'1B$，所以，$i$ $and$ $(-i)=A1B$&$A'1B=1B$，即$2^k$的值。

>如上提到的找到二进制位最低$1$的操作被称为$lowbit$，$lowbit$函数有许多实现方式，$x$&$-x$是最常用的一种。如果不支持访问负数，可以写成$x$&$(x$ $xor(x-1))$。

大致懂了吧$QwQ$，看起来树状数组也是个类似于前缀和的东西，区间和利用相减解决后我们继续讨论区间取$max$的问题。这里就需要明白最大值是不能相减的，所以拿$l$~$r$的区间来说，一个很伪的思路如下：

$1.$定义类似，$c[x]=max(a[x-lowbit(x)+1],...,a[x])$

$2.$修改，如果全部清空重新来一遍单次时间法度就达到了$nlog_2n$，显然太高了，观察发现$c[x]$需要的只有$c[x-2^0],c[x-2^1],c[x-2^2]...c[x-lowbit(x)+1]$（此处可能不需要也取不到，只是一个边界而已），也就是说在$c[1$~$x-1]$都正确的情况下更新的时间法度为$log(x)$，那么从原结点$l$根据$lowbit$向上爬，删去路径上的结点值，进行新的比较更新，总时间法度降到了两只$log$。

$3.$查询同理，向下爬（与树状树组取$max$），如果区间长度达不到$lowbit$那么减$1$继续（只能与原数组取$max$），相当于也是向下爬了一层，之前是最快速地爬。

这样问题就解决了，预处理时间法度是$nlog_2n$，查询/修改时间法度均为$(log_2n)^2$，而且总还是跑不满。

**树链剖分：**

大致就是将一棵树切成一些链从而配合数据结构实现区间操作。

*简单概念：*

重儿子：后代最多的儿子。

轻儿子：除重儿子外的儿子。

叶子节点没有儿子，自然也不会有重儿子和轻儿子。

重边：连接两个重儿子（父子关系）的边。

轻边：除重边外的边。

重链：一坨重边相连构成的链（以下链即重链）

---
重中之重：每一条链以轻儿子为起点，叶子结点也可以看做一条长度为0的链。

---
预处理：标记每个点的深度、父亲、子树大小、重儿子编号、映射后值以及编号、所在链的顶端。

递归时为使链编号连续应先处理重儿子，由于是深搜所以子树内编号也是连续的（虽然不查询子树没啥用）。

处理时让深度深的点向上跳到链顶端，操作这段之后再爬到链顶端的父亲，重复执行直到两点跑到同一条链上为止（一定是某一点成了另一点的祖先），最后再处理这段即可。

时间法度~~我太懒了~~把$rill7747$神仙的搬上来
>可以发现剖分后的树有如下性质：
①若$ (u,v) $是轻边，则有$sz_u > 2sz_v$。这个性质很显然。
②从根到某个点的路径上轻链、重链的个数是$ O(logn) $级别的。证明如下：
根据性质$1$，从根往下走，经过一次轻边，子树大小都会至少减小一半，所以轻边的条数是$ O(logn) $级别的，于是轻链的条数就是$ O(logn) $级别的；
重链与重链之间是由轻链隔开的，所以重链条数也是$ O(logn) $级别的。

**总结：**

将上述两者结合，开两个树状数组分别维护区间$max$和区间和。

$ID$得注意啊（哭了）。

~~作死的我，幸好树状数组常数小，不然三只$log$估计跑不过去。~~

时间复杂度$Θ(n(log_2n)^3)$~

***code***
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 30005
#define NN 60005
#define Max(x,y)(x>y?x:y)
#define lowbit(x)(x&-x)
#define For(i,x,y)for(i=x;i<=y;i++)
struct node
{
    int next,to;
}e[NN];
string o;
int head[NN],top[N],dep[N],hea[N],id[N],sz[N],fa[N],c[N],d[N],w[N],h[N],g,q,n;
int read()
{
    int A;
    bool K;
    char C;
    C=A=K=0;
    while(C<'0'||C>'9')K|=C=='-',C=getchar();
    while(C>'/'&&C<':')A=(A<<3)+(A<<1)+(C^48),C=getchar();
    return(K?-A:A);
}
void write(int X)
{
    if(X<0)putchar('-'),X=-X;
    if(X>9)write(X/10);
    putchar(X%10+48);
}
inline void sw_ap(int &_,int &__)
{
    _^=__^=_^=__;
}
inline void add(int u,int v)
{
    e[++g].to=v;
    e[g].next=head[u];
    head[u]=g;
}
void add1(int x,int v)
{
    while(x<=n)c[x]+=v,x+=lowbit(x);
}
int sum1(int x)
{
    int s=0;
    while(x)s+=c[x],x-=lowbit(x);
    return s;
}
void add2(int x)
{
    int i;
    while(x<=n)
    {
        d[x]=h[x];
        for(i=1;i<lowbit(x);i<<=1)d[x]=Max(d[x],d[x-i]);
        x+=lowbit(x);
    }
}
int sum2(int x,int y)
{
    int s=-INT_MAX;
    while(y>=x)
    {
        s=Max(s,h[y]);
        y--;
        while(y-lowbit(y)>=x)s=Max(s,d[y]),y-=lowbit(y);
    }
    return s;
}
int rangetot(int x,int y)
{
    int ans=0;
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]])sw_ap(x,y);
        ans+=sum1(id[x])-sum1(id[top[x]]-1);
        x=fa[top[x]];
    }
    if(dep[x]>dep[y])sw_ap(x,y);
    return ans+sum1(id[y])-sum1(id[x]-1);
}
int rangemax(int x,int y)
{
    int ans=-INT_MAX;
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]])sw_ap(x,y);
        ans=Max(ans,sum2(id[top[x]],id[x]));
        x=fa[top[x]];
    }
    if(dep[x]>dep[y])sw_ap(x,y);
    return Max(ans,sum2(id[x],id[y]));
}
void update(int x,int z)
{
    add1(id[x],z-w[id[x]]);
    w[id[x]]=h[id[x]]=z;
    add2(id[x]);
}
void dfs1(int x,int y,int z)
{
    int v,i;
    dep[x]=z;
    fa[x]=y;
    sz[x]=1;
    for(i=head[x];i;i=e[i].next)
    {
        v=e[i].to;
        if(v==y)continue;
        dfs1(v,x,z+1);
        sz[x]+=sz[v];
        if(sz[v]>sz[hea[x]])hea[x]=v;
    }
}
void dfs2(int x,int z)
{
    int v,i;
    id[x]=++q;
    h[q]=w[x];
    add1(q,w[x]);
    add2(q);
    top[x]=z;
    if(!hea[x])return;
    dfs2(hea[x],z);
    for(i=head[x];i;i=e[i].next)
    {
        v=e[i].to;
        if(v!=fa[x]&&v!=hea[x])dfs2(v,v);
    }
}
int main()
{
    int i,x,y;
    n=read();
    For(i,1,n-1)
    {
        x=read(),y=read();
        add(x,y),add(y,x);
    }
    For(i,1,n)w[i]=read();
    dfs1(1,0,1);
    dfs2(1,1);
    q=read();
    For(i,1,n)w[i]=h[i];
    while(q--)
    {
        cin>>o;
        x=read(),y=read();
        if(o=="CHANGE")
        {
            update(x,y);
            continue;
        }
        else if(o=="QMAX")write(rangemax(x,y));
        else write(rangetot(x,y));
        putchar('\n');
    }
    return 0;
}
```
>感谢观看！
