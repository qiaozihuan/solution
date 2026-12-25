Upd on 230717：修改些许笔误，感谢 [hhhoppitree](https://www.luogu.com.cn/user/183609) 的更正。
# 
厉害！
# 
先考虑特殊性质 A：

其等价于 $\forall [2,n]$，$fa_i <i$，那么可以推出 $fa_2=1$。

我们考虑对于每一个点 $i$，找到其唯一的父亲。

考虑：已经确定了 $i$ 到 $1$ 的路径上所有点（除去两端）的父亲，该如何确定 $i$ 点的父亲。

我们能笃定 $x$ 的父亲 $fa_x$ 为 $y$ 当且仅当我们询问 $(fa_y,x)$ 时得到 $y$。

那就先将 $i$ 的父亲 $fa_i$ 设为 $2$，然后一直查询 $(fa_i,i)$ 的中点，直到能笃定 $i$ 的父亲。

这样每次查找 $fa_i$ 的代价是 $\log $ 级别的。

两个需要注意的细节：
1. 注意有可能 $fa_i=1$，此时的确定条件会改变。
2. 要先花 $n$ 的代价处理出每个节点到 $1$ 的距离的奇偶性，否则总询问上限是 $2 \sum \log i$ 级别的。

这样就有 40 pts 了。
# 
如果没有 $fa_i<i$？

那便无法确定 $fa_2=1$，也就是说，我们需要找到一个与 $1$ 相邻的点。

先给一个结论：$\forall i \in [1,n]$，记 $m=\max\{\operatorname{lowbit}(i)\}$，那么 $\sum\limits_ {i=1}^n [\operatorname{lowbit}(i)=m]=1$ 且 $2^{\lfloor \log n \rfloor}=\sum\limits_ {i=1}^n[\operatorname{lowbit}(i)=m]i$。

反证即可。

那只需查询一遍 $[2,n]$ 和 $1$ 的中点，找到能倍长最多次的 $i$ 即可。
# 
但还没有结束！

此时我们不能保证在寻找 $fa_i$ 时，其到 $1$ 的路径上所有点父亲均已知。

但这不难解决，我们考虑更改求解顺序，在节点 $x$ 的父亲已知时再查询有关 $x$ 和 $fa_x$ 的询问。

具体做法就是，每次询问后如果还是不能确定父亲，那就将这个点挂到新的询问点上。
# 
实现细节看代码。

```cpp
const int N=1e4+3;
bool*MS;
int id,n,m,a[N],sk[N],d[N],f[N],fa[N],*p;
bool tg[N];
struct js
{
  js*nxt;
  int v;
}e[N],*ind=e+1,*hd[N];
sd vector<int>q[N];
bool*MT;
il int _Q(int x,int y){return wrt("? ",x,' ',y,'\n'),cout.flush(),rd(x),x;}
il void add(int u,int v){return *++ind={hd[u],v},hd[u]=ind,++d[v],void();}
void Solve()
{
  rd(id,n),m=2,p=sk,tg[1]=1;
  for(int i=2;i<=n;++i) a[i]=_Q(1,i),a[i]&&(add(i,a[i]),7),tg[i]=a[i];
  for(int i=1;i<=n;++i) d[i]||(*++p=i);
  #define _v (i->v)
  for(int u;p-sk;)
  {
    u=*p--,f[m]<f[u]&&(m=u);
    for(js*i=hd[u];i;i=i->nxt) cx(f[_v],f[u]+1),--d[_v]||(*++p=_v);
  }
  #undef _v
  fa[m]=1,p=sk,*++p=m;
  for(int i=2;i<=n;++i) i^m&&(q[m].push_back(i),7);
  for(int u,x;p-sk;)
  {
    u=*p--;
    for(int v:q[u])
      if(tg[u]^tg[v]) x=_Q(v,fa[u]),x^u?q[x].push_back(v),7:(fa[v]=u,*++p=v);
      else x=_Q(v,u),fa[u]^x?q[x].push_back(v),7:(fa[v]=fa[u],*++p=v);
    sd vector<int>().swap(q[u]);
  }
  wrt("!\n");
  for(int i=2;i<=n;++i) wrt(i,' ',fa[i],'\n');
  cout.flush();
  return;
}
```

[$\color{green}{\checkmark}$](https://www.luogu.com.cn/record/115984132)。
