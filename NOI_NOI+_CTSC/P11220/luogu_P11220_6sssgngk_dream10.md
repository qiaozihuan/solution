### 题意简述

简单讲讲我是怎么看错题的 


- $0 \le x,y,z \le n$，$x \neq y$。
- 存在至少一个”完美的“序列 $b$，使得十进制下有 $b_1=x$，$b_s = y$。其中 $s$ 为序列长度。
- 存在至少一个”完美的”序列 $c$，使得十进制下有 $c_1=z$。同时，对于上述**任意的** $b$，均有**恰好**一对 $(i, j)$，满足 $1 \le i \le |b|$，$1 \le j \le |c|$，使得 $b_i = c_j$。

我看成对于任何一个 $b$ 序列，都有这么一个 $c$ 序列存在。实际上，应该是存在一个 $c$ 序列，对于任何一个 $b$ 成立。 

$\forall b \ \exist c \neq \exist c \ \forall b$。

题意请看[链接](https://www.luogu.com.cn/problem/P11220)。

### 题意转换

对于这四种操作，$1,2$ 互为逆操作，$3,4$ 互为逆操作，出现的数又是 $O(n)$ 的级别，想到建图，点数为 $n+1$，边数 $O(n)$。这时候一个完美的序列，就是图上的一条简单路径（点不重复）。对于每个 $z$ ，要求有一条从它开始的路径 $c$，有多少个有序 $(x,y)$ 使得 $x$ 到 $y$ 的任何一条路径 $b$ 都和路径 $c$ 有恰好一个交点。

### 解决问题

思考固定 $x,y$ 的情形，由于是点的联通性问题，所以先点双缩点，建立一颗圆方树。然后发现有一些必经的原点和方点。一个点双里不是割点的点总是可以有一条路径不经过的。如果 $z$ 是这个路径上的圆点，那么只有 $z$ 的序列条件就满足；如果是 $z$ 在经过方点连出去的某个圆点上，那么如果 $z$ 在这个点双里的路径 $c$ 长度大于 $1$ 则显然存在序列 $b$ 可以与其完全重合。然而长度为 $1$ 时又可以绕开，所以不可能。另外的情况就是 $z$ 不在这个路径周围，但是可以延伸出来一个路径到这个 $b$ 路径上的一个必经圆点。

然后将思维反向，因为题目让我们固定 $z$。把 $z$ 放到圆方树上，这时候应该是分类讨论：

- z 是 $b$ 路径的端点，贡献 $2n$。
- z 是 $b$ 路径上的必经点，这时候需要利用和的平方公式计算，略。
- z 延伸出去是 $b$ 路径的端点，那么可以对这个进行换根处理。
- z 延伸出去是 $b$ 路径的一个必经圆点，那么既需要用换根，也要用和的平方公式。

$(x_1+x_2+ \dots +x_n)^2-x_1^2-x_2^2-...x_n^2=2\sum_{1\leq i < j 
\leq n}x_ix_j$

代码应该蛮清晰的，见后，有注释。

### 总结

此题最新颖的在于图论模型的隐藏，这启发我们要善于建立模型，理解图的本质。然后就是发现性质，关注联通性，使用控制变量法。直播讲解的时候讲了一个 $O(n \log_3 n)$ 的做法，这里就是 $Bonus$ 的换根 $O(n)$。我认为换根非常考验能力，反正我调了很久，所以附上标程。


```cpp
#include<bits/stdc++.h>
using namespace std;

int n,W;
const int MAXN=300010;
int h[MAXN];
struct Edge{
    int ne,to;
}e[MAXN*5];int eid;
void add(int x,int y){
    if(x==y)return;
    // printf("%d %d\n",x,y);
    e[eid].ne=h[x],e[eid].to=y,h[x]=eid++;
}
int a[30];int len;
int pw3[30];
int dfn[MAXN],low[MAXN],dfc,stk[MAXN],tp;
vector<int> c[MAXN];//一个点所属于的点双
int num;//点双编号
int w[MAXN<<1];
void tarjan(int x){
    dfn[x]=low[x]=++dfc;
    stk[++tp]=x;
    for(int i=h[x];~i;i=e[i].ne){
        int y=e[i].to;
        if(!dfn[y]){
            // if(x==0){
            //     printf("yy %d\n",y);
            // }
            tarjan(y);
            low[x]=min(low[x],low[y]);
            if(low[y]==dfn[x]){
                ++num;
                do{
                    w[num]++;
                    c[stk[tp]].emplace_back(num);
                    tp--;
                }while(stk[tp+1]!=y);
                c[x].emplace_back(num);
            }
        }
        else low[x]=min(low[x],dfn[y]);
    }
}
vector<int> G[MAXN<<1];
/*
siz 子树内圆点个数
f 子树内每个圆点的 siz-1 之和
g 换根之下的 f
p 选子树的两个不同圆点，在不同的儿子子树的方案
q 子树圆点的 p 之和
q2 换根之下的 q 
*/
typedef long long ll;
ll ans[MAXN<<1],siz[MAXN<<1];
ll f[MAXN<<1],g[MAXN<<1],p[MAXN<<1],q[MAXN<<1],q2[MAXN<<1];
void dfs1(int x,int Fa){
    f[x]=g[x]=p[x]=q[x]=q2[x]=0;
    siz[x]=x<=n;
    for(auto y:G[x]){
        if(y==Fa)continue;
        dfs1(y,x);
        siz[x]+=siz[y];
        f[x]+=f[y];
        q[x]+=q[y];
        if(x<=n)p[x]-=(ll)(siz[y])*(siz[y]);
    }
    if(x<=n){
        p[x]+=(ll)(siz[x]-1)*(siz[x]-1);
        q[x]+=p[x];
        f[x]+=siz[x]-1;
    }
}
void dfs2(int x,int Fa){
    ll sum=0,sum2=0;
    for(auto y:G[x]){
        if(y==Fa)continue;
        sum+=f[y];
        sum2+=q[y];
    }
    for(auto y:G[x]){
        if(y==Fa)continue;
        if(x<=n){
            g[y]=g[x]+sum-f[y]+n+1-siz[y]-1;
            q2[y]=q2[x]+sum2-q[y]
                +p[x]-(ll)(siz[x]-1)*(siz[x]-1)+(ll)(n+1-siz[y]-1)*(n+1-siz[y]-1)+(ll)siz[y]*siz[y]-(ll)(n+1-siz[x])*(n+1-siz[x]);
        }else{
            g[y]=g[x]+sum-f[y];
            q2[y]=q2[x]+sum2-q[y];
        }
        dfs2(y,x);
    }
}
void dfs3(int x,int Fa){
    ans[x]=2*(n+1-1);
    ans[x]+=(ll)(n+1-1)*(n+1-1);
    for(auto y:G[x]){
        if(y==Fa)continue;
        dfs3(y,x);
        ans[x]-=(ll)siz[y]*siz[y];
        ans[x]+=f[y]*2;
        ans[x]+=q[y];
    }
    ans[x]-=(ll)(n+1-siz[x])*(n+1-siz[x]);
    ans[x]+=g[x]*2;
    ans[x]+=q2[x];
}
signed main(){
    // freopen("ternary4.in","r",stdin);
    // freopen("ternary.out","w",stdout);
    cin>>n>>W;
    memset(h,-1,sizeof h);
    pw3[0]=1;for(int i=1;i<=20;++i)pw3[i]=pw3[i-1]*3;
    for(int i=0;i<=n;++i){
        if(i*3+0<=n)add(i,i*3+0);
        if(i*3+1<=n)add(i,i*3+1);
        if(i*3+2<=n)add(i,i*3+2);
        add(i,i/3);
        int j=i;len=0;
        while(j){a[++len]=j%3;j/=3;}
        if(i<=W&&a[1]>0){
            int y=i/3+a[1]*pw3[len-1];
            if(y<=n)add(i,i/3+a[1]*pw3[len-1]);
        }
        if(len>=2&&a[len-1]>0){
            int y=(i-a[len]*pw3[len-1])*3+a[len];
            if(y<=W)add(i,y);
        }
    }
    num=n;
    for(int i=0;i<=n;++i)
        if(!dfn[i])tp=0,tarjan(i);
    for(int i=0;i<=n;++i)
        if(c[i].size()>0)
            for(auto j:c[i]){
                G[i].emplace_back(j);
                G[j].emplace_back(i);
            }
    dfs1(0,-1);
    dfs2(0,-1);
    dfs3(0,-1);
    for(int i=0;i<=n;++i)printf("%lld\n",ans[i]);
    return 0;
}

```


### 结语

本人能力有限，如果题解有纰漏，错误或者不足之处，欢迎私信我指正。祝各位 CSP rp++，望审核通过。
