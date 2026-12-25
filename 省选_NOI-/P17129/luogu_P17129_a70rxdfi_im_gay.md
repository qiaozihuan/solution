异或可以看作二进制数之间的编辑距离，由此可得

$$(x \oplus z) \oplus (z \oplus y) \ge x \oplus y$$

由此可知，我们如果有相邻三个数 $x,z,y$，单步最优决策一定是将其改为 $x,x,y$ 或 $x,y,y$。如果我们后面要修改这里的 $x,x$ 为 $x',x'$，我们可以在一开始就令 $p \gets x'$，这里代价仍然是单次修改。所以我们相当于删除了这个 $z$。

这样，我们相当于保留子序列 $b$，代价是 $C(n-|b|)+V_b$。

我们把 $-C|b|$ 摊到每个元素，有 dp 做法：

$$f_i \gets f_j-C+(a_i \oplus a_j)$$

注意这个做法需要令 $a_0=a_{n+1}=0$，答案是 

$$C(n+1)+f_{n+1}$$

复杂度 $\mathcal O(n^2)$。

优化思路是，我们枚举 $a_j$ 可以做到 $\mathcal O(nV)$。但这样太不牛了，我们把 $a_j$ 的高低位拆开。

具体地令 $a_j = H_j \times 2^9 + L_j(0 \le H_j,L_j < 2^9)$，记 $g_{x,L}$ 表示低位为 $L$ 的 $j$ 中，$f_j+(x \oplus H_j) \times 2^9$ 的最小值。转移

$$f_i \gets g_{H_i,v}+(v \oplus L_i)-C$$

时间复杂度 $\mathcal O(n\sqrt V)$ 可以通过。

---

但是这也太 trivial 了，有没有更强力的做法！

考虑对 $a$ 建出 01-trie 然后 dfs，子树内维护一个 $\min f$ 的值，然后暴搜时加上剪枝。这个跑得也飞快。

> ~~21 世纪，是暴搜的世纪。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll inf=1e16;
const int N=4000005,M=100005;

struct node{int ch[2];ll mf;}tr[N];

int n,tot=1,a[M];
ll C,f[M],ans;

inline void ins(ll v,ll fv){
    int u=1;
    if(fv<tr[u].mf)tr[u].mf=fv;
    for(int i=17;i>=0;i--){
        int b=(v>>i)&1;
        if(!tr[u].ch[b]){
            tr[u].ch[b]=++tot;
            tr[tot]={{0,0},inf};
        }
        u=tr[u].ch[b];
        if(fv<tr[u].mf)tr[u].mf=fv;
    }
}

inline void dfs(int u,int dep,int val,int cx){
    if(tr[u].mf+cx>=ans)return;
    if(!~dep)return void(ans=tr[u].mf+cx);
    int b=(val>>dep)&1;
    int cs=tr[u].ch[b],cd=tr[u].ch[b^1];
    if(cs)dfs(cs,dep-1,val,cx);
    if(cd)dfs(cd,dep-1,val,cx|(1<<dep));
}

inline ll query(ll v){
    ans=inf;
    dfs(1,17,v,0);
    return ans;
}

void solve(){
    cin>>n>>C;a[n+1]=0,tot=1;
    tr[1]={{0,0},inf};
    for(int i=1;i<=n;i++)cin>>a[i];
    ins(0,0);
    for(int i=1;i<=n+1;i++){
        f[i]=query(a[i])-C;
        ins(a[i],f[i]);
    }
    cout<<C*(n+1)+f[n+1]<<'\n';
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    int T;cin>>T;while(T--)solve();
}
```
