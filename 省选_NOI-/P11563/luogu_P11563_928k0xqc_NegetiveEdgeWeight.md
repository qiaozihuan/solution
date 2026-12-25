非常有趣的题。~~讲个笑话作者花了一节课才看懂样例。~~

> 2026/7/17 upd：
>
> 题解代码忘开 `long long` 了，严肃修改。

---

观察题目的条件，可以发现可以把 $a_i=p_i$ 和 $a_{p_i}=i$ 当作一条图 $P$ 上的 $i\longleftrightarrow p_i$ 的一条无向边，把原 $a_i$ 的序列当作一条图 $A$ 上的一条 $i\rightarrow a_i$ 的有向边。

由于 $a$ 是一个排列，所以 $A$ 的每个点入度和出度不大于 $1$。那么 $P$ 中的每个点的度也不能超过 $2$。出现重边的时候计算度数要把重边当作一条边。

那么这时候 $A$ 应该是由若干个有向环以及若干个带重边的链组成的。

环可以随便定向，记环的数量为 $k$，方案数就是 $2^{k}$。链的头和尾会分别少一个入度和出度，所以要把所有的链头尾相接，记链的数量为 $q$，由于链可以随便头尾拼接也可以随便定向，方案数就是 $2^{q}\times{q}!$。

---

这时候你会发现你在考虑有重边的点对（即二元环）的时候会出现重复，所以要对二元环进行容斥。

:::info[说明]
作者太 tang 了不会做这一部分，借鉴了[这篇题解](https://www.luogu.com.cn/article/oqnal5sc)。
:::

设 $A$ 中**恰好**有 $r$ 个二元环时有 $f(r)$ 种链的组合方式，那么链的总答案就是

$$s=\sum_{i=0}^{k}f(i)$$

套路的把恰好转化为钦定，设 $A$ 中**钦定**有 $r$ 个二元环时有 $g(r)$ 种链的组合方式。容易算出

$$g(r)=\dbinom{k}{r}2^{q-r}(q-r)!$$

$f(r)$ 和 $g(r)$ 之间存在以下关系：

$$g(r) = \sum_{i=r}^k \binom{i}{r} 2^{i-r} f(i)$$

然后作者不会容斥。

发现这个柿子很像二项式反演的形式，我们在等式两边同乘 $2^r$：

$$2^r \cdot g(r) = \sum_{i=r}^k \binom{i}{r} 2^i \cdot f(i)$$

此时，我们令 $G(r) = 2^r \cdot g(r)$，且 $F(i) = 2^i \cdot f(i)$，就转化好了：

$$G(r) = \sum_{i=r}^k \binom{i}{r} F(i)$$

然后二项式反演，得到

$$F(r) = \sum_{i=r}^k (-1)^{i-r} \binom{i}{r} G(i)$$

将 $G(i) = 2^i \cdot g(i)$ 和 $F(r) = 2^r \cdot f(r)$ 代回原式：

$$2^r \cdot f(r) = \sum_{i=r}^k (-1)^{i-r} \binom{i}{r} 2^i \cdot g(i)$$

两边同除以 $2^r$，并合并指数项：

$$f(r) = \sum_{i=r}^k (-1)^{i-r} 2^{i-r} \binom{i}{r} g(i) = \sum_{i=r}^k (-2)^{i-r} \binom{i}{r} g(i)$$

把这个东西套回 $s=\sum_{i=1}^{k}f(i)$：

$$s = \sum_{r=0}^k \sum_{i=r}^k (-2)^{i-r} \binom{i}{r} g(i)$$

内层这一部分可以交换求和顺序，补上一个 $1^r$：

$$\sum_{r=0}^i \binom{i}{r} (-2)^{i-r} 1^r$$

根据二项式定理 $(a + b)^i = \sum_{r=0}^i \binom{i}{r} a^{i-r} b^r$，令 $a = -2,b = 1$，那后面那一部分就变成了 $(-1)^i$。

最后得到 

$$s = \sum_{i=0}^k (-1)^i g(i)=\sum_{i=0}^k (-1)^i \binom{k}{i} 2^{q-i} (q-i)!$$

然后就做完了。

---
按题解中的柿子模拟即可。（什
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define For(a,b,c) for(int a=b;a<=c;a++)
#define Fro(a,b,c) for(int a=b;a>=c;a--)
#define Fov(e,g) for(auto e:g)
#define pb push_back
using namespace std;
constexpr int N=1e6+5,MOD=998244353;
int fc[N],fcv[N],pw[N];
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)
            res=res*a%MOD;
        a=a*a%MOD;
        b>>=1;
    }
    return res;
}
int f(int n,int m){
    if(n<m||m<0)
        return 0;
    return fc[n]*fcv[m]%MOD*fcv[n-m]%MOD;
}
// 存边结构，vis用于处理无向图的重边
struct Edge{
    int u,v,vis;
}e[N];
vector<int> g[N]; // g 存的是关联的边的编号，而非直接存点
int deg[N],vis[N];
// cnt: 联通块大小; ring: 长度>=3的普通环数量; ring_: 独立的二元环数量(即推导中的k); chain: 带有重边的链的总数
int cnt,ring,ring_,chain;
// DFS 遍历图的联通块，判断结构类型并动态修正点度数
void dfs(int u,int fa,int& tp){
    cnt++;
    vis[u]=1;
    Fov(ei,g[u]){
        if(e[ei].vis)
            continue;
        e[ei].vis=1; // 标记边已访问，避免无向图中同一条边（重边）来回走
        int v=e[ei].u^e[ei].v^u; // 异或技巧获取边的另一端点
        if(v==fa){
            tp=1; // 遇到走向父节点的未访问边，说明出现了“重边”（二元环），标记为类型 1
            deg[v]--; // 扣除重边导致的额外度数，以便后续合法性校验
            deg[u]--;
        }
        else{
            if(vis[v])
                tp=2; // 遇到已访问的非父节点，说明是长度 >= 3 的普通环，标记为类型 2
            else
                dfs(v,u,tp);
        }
    }
}
signed main(){
    int n;
    cin>>n;
    fc[0]=pw[0]=1;
    For(i,1,n){
        fc[i]=fc[i-1]*i%MOD;
        pw[i]=pw[i-1]*2%MOD;
    }
    fcv[n]=qpow(fc[n],MOD-2);
    Fro(i,n-1,0)
        fcv[i]=fcv[i+1]*(i+1)%MOD;
    For(i,1,n){
        int x;
        cin>>x;
        e[i]={i,x,0};
        g[i].pb(i);
        g[x].pb(i);
    }
    For(i,1,n)
        deg[i]=g[i].size();
    // 遍历所有尚未访问的节点，划分联通块
    For(i,1,n)
        if(!vis[i]){
            cnt=0;
            int tp=0;
            dfs(i,0,tp);
            if(tp==1){
                chain++; // 只要带重边，就视作一条链
                if(cnt==2)
                    ring_++; // 如果点数恰好为2，说明是独立的二元环，也就是容斥公式中的 k
            }
            else if(cnt>1)
                ring++; // 大于1个点的纯环，也就是普通简单环
        }
    // 剥离重边影响后，任何点度数若大于2，则绝对无法被若干不相交的环/链覆盖
    For(i,1,n)
        if(deg[i]>2){
            cout<<0;
            return 0;
        }
        
    int ans=0;
    // 根据二项式反演推导的容斥公式计算链部分的答案
    For(i,0,ring_){
        // 计算钦定 i 个二元环自交时的方案数
        int term=f(ring_,i)*fc[chain-i]%MOD*pw[chain-i]%MOD;
        // 奇数项系数为负，偶数项系数为正
        if(i&1)
            ans=(ans-term+MOD)%MOD;
        else
            ans=(ans+term)%MOD;
    }
    // 最后乘上普通简单环部分的不同定向方案数 (每个长度>=3的环有顺/逆时针 2 种定向)
    ans=ans*pw[ring]%MOD;
    cout<<ans;
    return 0;
}
```
:::
:::info[AI 使用说明]
使用 Gemini 3.1 Pro 为代码添加注释。添加的注释经过作者检查。

使用 Gemini 3.1 Pro 修正了若干个算式的正确性。
:::
