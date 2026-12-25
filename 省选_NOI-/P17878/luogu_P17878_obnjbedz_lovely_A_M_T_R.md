## 题意

给定一棵 $n$ 个点的树，点 $i$ 有点权 $w_i$。删去 $2k$ 条边（$2k\le n-1$）得到 $2k+1$ 个连通块，求这些连通块权值的中位数的最大值。

注意到，「删 $2k$ 条边」和「划分成奇数个连通块」是等价的，所以下面只讨论「把树划分成奇数个连通块」。

## 思路

考虑到中位数很难直接 DP，而中位数能否 $\ge x$很容易判定，而且这个判定关于 $x$ 单调（$x$ 越小越容易满足），于是二分答案。

设分出 $m=2k+1$ 块，块权值为 $S_1,\dots,S_m$。排好序后中位数是第 $\frac{m+1}{2}$ 小的数。中位数的本质是**排序后左右两边元素个数一样多**，于是

$$\text{中位数}\ge x\iff \#\{S_i\ge x\}\ge \frac{m+1}{2}\iff \#\{S_i\ge x\}>\#\{S_i<x\}.$$

注意是「不小于 $x$」，等于 $x$ 的块算在满足的那一边。

定义

$$s_i=\begin{cases}+1,&S_i\ge x\\-1,&S_i<x\end{cases}$$

上面的条件就是 $\sum s_i>0$。

所以 $\mathrm{check}(x)$ 只需判定，是否存在一种划分，使 $\sum s_i>0$。不难想到使用树形 dp。

假定树以 $1$ 为根。对点 $u$ 的子树，记两个量：

$t_u$：子树内已经封闭（不会再和 $u$ 的连通块相连）的那些连通块的 $s_i$ 之和；

$S_u$：当前包含 $u$ 的那个连通块的权值和（它还可能继续并到父亲上去）。

一开始 $u$ 自己单独成一块、还没封闭，即 $t_u=0,\ S_u=w_u$。

合并儿子 $v$ 时，对边 $(u,v)$ 只有两种选择：

|选择       |新的 $t_u$  |新的 $S_u$ |
|:-------:|:--------:|:-------:|
|保留边 (u,v)|$t_u+t_v$ |$S_u+S_v$|
|删除边(u,v) |$t_u+t_v+s_v$|$S_u$    |

第二行中 $v$ 所在的块就此封闭，贡献 $s_v\in\{+1,-1\}$。

最后根所在的块也要封闭，总和为 $t_1+s_1$。只要存在某个状态使 $t_1+s_1>0$，$\mathrm{check}(x)$ 就返回真。

但是，如果老老实实把所有 $t_u$ 都记下来，转移是 $O(\text{size}^2)$ 的，过不了 $10^5$。而如果只记一个“最优” $t_u$ 和 $S_u$ 的话，$S_u$ 的不确定性会导致难于判断孰优孰劣。不过关键就在于 $S_u$ 的不确定性最多造成 $2$ 的误差，因此我们将 $t_u$ 分成奇偶两种情况考虑。

奇偶性相同时，若状态 $A$ 的 $t$ 比状态 $B$ 的 $t$ 大至少 $2$（同奇偶的两个不同整数至少差 $2$），那么不管上面怎么删边、怎么并块，$A$ 的最终总和至少是 $t_A-1$，而 $B$ 至多是 $t_B+1\le t_A-1$，所以 $B$ 一定不会更优，可以直接丢掉。

于是每个点对每种奇偶性只保留 $t$ 最大的状态；$t$ 相同时保留 $S$ 最大的那个（$S$ 越大，封口时越容易 $\ge x$，合并时也只会变大，所以越大越好）。

这样每个点只有两个状态；合并一个儿子时枚举 $2\times2$ 种组合、$2$ 种选择，$O(1)$ 转移。单次 $\mathrm{check}$ 的复杂度就是 $O(n)$。

四、复杂度

$\mathrm{check}$ 一次 $O(n)$，二分 $O(\log V)$，其中 $V=\sum|w_i|\le 10^{18}$。时间复杂度 $O(N\log V)$，空间 $O(n)$。

## 代码

```
#include<bits/stdc++.h>
#define getchar getchar_unlocked
#define rep(c,a,b) for(int c=a;c<=b;c++)
#define nrep(c,a) for(auto c:a)
#define cin(a) a=read()
using namespace std;
typedef long long ll;
const ll inf=-2e18;
ll read(){
    ll x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
}
const int N=1e5+5;
int c,T,n,u,v;
ll w[N],l,r,ans,t[N][2],s[N][2];
vector<int>side[N];
void dfs(int u,int fa,ll x){
    nrep(v,side[u]){
        if(v==fa)
            continue;
        dfs(v,u,x);
    }
    nrep(v,side[u]){
        if(v==fa)
            continue;
        ll nt[2]={inf,inf}, ns[2]={inf,inf};
        rep(a,0,1)
            if(t[u][a]!=inf)
                rep(b,0,1)
                if(t[v][b]!=inf){
                    ll i1=t[u][a]+t[v][b],s1=s[u][a]+s[v][b];      //保留边(u,v)
                    if(i1>nt[i1&1]||(i1==nt[i1&1]&&s1>ns[i1&1]))
                        nt[i1&1]=i1,ns[i1&1]=s1;
                    ll i2=i1+(s[v][b]>=x?1:-1),s2=s[u][a];     // 断开 (u,v)
                    if(i2>nt[i2&1]||(i2==nt[i2&1]&&s2>ns[i2&1]))
                        nt[i2&1]=i2,ns[i2&1]=s2;
                }
        rep(a,0,1)
            t[u][a] = nt[a], s[u][a] = ns[a];
    }
}
bool check(ll x){
    rep(i,1,n) t[i][0]=0, s[i][0]=w[i], t[i][1]=s[i][1]=inf;
    dfs(1,0,x);
    return (t[1][1]+(s[1][1]>=x?1:-1)>0)||(t[1][0]+(s[1][0]>=x?1:-1)>0);
}
int main(){
    cin(c),cin(T);
    while(T--){
        cin(n);
        l=r=0;
        rep(i,1,n){
            cin(w[i]);
            if(w[i]<0)
                l+=w[i];
            else
                r+=w[i];
            side[i].clear();
        }
        rep(i,1,n-1){
            cin(u),cin(v);
            side[u].push_back(v);
            side[v].push_back(u);
        }
        while(l<r){
            ll mid=l+r+1>>1;
            if(check(mid))
                l=mid;
            else
                r=mid-1;
        }
        write(l);
        putchar('\n');
    }
    return 0;
}
```
:::info[AI 使用说明]
本篇文章在写作完成后使用 DeepSeek 进行了润色。
:::
