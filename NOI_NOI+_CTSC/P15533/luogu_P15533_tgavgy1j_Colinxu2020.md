不妨先考虑如果树中只有开朗型的点，那么两点间的距离会如何变化，我们发现链上的情况具有代表性，不妨分析一下，如果链是 `1->2->3->4->5->6`，考察 $1$ 到 $6$ 的距离。

- 最开始的最短路：`1->2->3->4->5->6`，距离为 $5$；
- 第一天：`1->3->5->6`，距离为 $3$，注意到我们跳过了 $\lfloor\frac x2\rfloor$ 个点；
- 第二天：`1->5->6`，距离为 $2$，同样的，跳过了 $\lfloor \frac x2 \rfloor$ 个点；
- 第三天：`1->6`，距离为 $1$，同样跳过了 $\lfloor \frac x2 \rfloor$ 个点。
- 从第四天开始：最短路不再有任何变化。

于是猜想在只有开朗型的点，树为链的情况下，若 $u,v$ 初始距离为 $w$，在第 $T$ 天，距离恰好为 $\lceil \frac{w}{2^T} \rceil$。

::::info[证明]{open}
假设 $T-1$ 天最短路为 $p_0, p_1, \cdots, p_{m}$，其中 $m$ 是路径长度，因为在 $\forall 0 \leq i \lt m-2,T-1$ 天存在 $(p_i,p_{i+1})$ 的边与 $(p_{i+1},p_{i+2})$ 的边，因而第 $T$ 天存在 $(p_i,p_{i+2})$ 的边，若 $m$ 为偶数，在第 $T$ 天存在 $p_0,p_2,\cdots,p_{m}$ 的路径，长度为 $\frac m2$，若 $m$ 为奇数，在 $T$ 天存在 $p_0,p_2,\cdots,p_{m-1},p_m$ 的路径，长度为 $\frac {m+1}2$，这两种情况下，都满足长度为 $\lceil \frac m2 \rceil$，因此，第 $T$ 天的路径长度上界为 $\lceil \frac m2 \rceil$。

而假设 $T$ 天的路径长度下界小于 $\lceil \frac m2 \rceil$，设路径为 $x_0,x_1,\cdots,x_k$，其中 $k$ 是新的路径长度，满足 $k \lt \lceil \frac m2 \rceil$，考察路径上的每一条边，要么这条边在 $T-1$ 天就存在，要么这条边是在第 $T$ 天添加的，那么依据题设条件，必然存在一个中间点，使得边的两个端点可以途径中间点到达，无论哪种情况，在 $T-1$ 天上这条边两个端点的距离不超过 $2$，因此在 $T-1$ 天，这条路径的总距离小于 $m$，这与 $m$ 是最短路径的长度矛盾，证毕。
::::

那么考虑推广到树不是链的情况，我们发现，每一天距离发生变化的函数是（非严格）单增函数，因而，如果一条路径在初始是最短路，那么在任意时刻一定都是一条（非严格）最短路，而在最开始的树上，任意两点的最短路就是树上路径，因此，答案只由树上路径上的点和边决定，我们发现，如果将这条路径提出来，可以得到一个链，也就是说，树上任意两点的答案，等于这两个点的路径构成的链上的答案。因而，对于任意树，我们都可以类比链上的情况，每天的距离变为 $\lceil \frac x2 \rceil$。

---

那么我们已经解决了没有内向点的情况，于是考虑来解决一下内向点的情况，因为上面已经说明，任意树上的问题都可以类比到链上解决，于是不妨考虑链上的情况，首先考虑一个最特殊的情况，只有链的两个端点是内向点（链上有 $\geq 3$ 个点）。

- 初始最短路：`1->2->3->4->5->6`，长度为 $5$；
- 第一天：`1->2->4->6`，距离为 $3$;
- 第二天：`1->2->6`，距离为 $2$；
- 第三天及以后：路径长度不在减少。

我们发现，在路径长度变为 $2$ 之前，仍然遵循上面的没有内向点时的变化规律，而在路径长度变为 $2$ 后，路径长度将无法再减少。

::::info[证明]{open}
假设在 $T$ 天，链的两个端点距离为 $1$，即存在一条边连接链的两个端点，因为基本假设为这两个点的树上路径上存在其他点，因此这条边不可能在最初始存在，而假设这条边在后面生成，考察生成条件 $(u,w)$ 能生成当且仅当 $(u,v),(v,w)$ 存在，且 $u,v$ 为开朗型，但这里边的两端均为内向型，所以也不可能通过这种情况生成，矛盾。

而在路径长度变为 $2$ 之前，显然是可以类比均为开朗型时的推导的。
::::

进一步的，这个结论也在树上成立。那么我们再考虑一下若不仅仅链上的两个端点为内向点怎么算，我们发现，所有新增的边都不可能跨过内向点，因此，链上任意两个内向点之间的路径可以独立考虑，我们可以把一个链拆为：至多两个一个开朗点到一个内向点的路径，和若干个内向点到内向点的路径，最后的这些部分可以直接套用上面的分析，而对于内向到开朗的路径，因为我们存在一个端点可以作为开朗点，让路径压缩，所以还是可以得到 $1$ 的最短路的。

---

考虑到任意一段路径的长度减少的非常快，至多 $\log n$ 次路径的长度就会减少到 $1/2$ 的下界，而停止继续减少，而 $t$ 还在增加，因此，在 $\log n$ 次后的天数，我们不可能得到最优解，只需要考虑前 $\log n$ 的天数。

---

到这里，正解已经呼之欲出。对于每次询问，我们考虑分类讨论：

1. $u,v$ 的路径上没有内向点，此时，直接适用我们最开始的分析，朴素求值即可；
2. $u,x$ 的路径上没有内向点（$x$ 是 LCA）而 $v,x$ 的路径上有内向点，此时，我们找到 $v,x$ 路径上深度最小的内向点 $p$（树上倍增） 和深度最大的内向点 $q$（预处理），可以拆为 $u$ 到 $p$，$v$ 到 $q$，和 $p,q$ 三段，对于前两部分，我们同样可以直接朴素求值，对于 $p,q$ 的部分，我们无法暴力拆出每一个部分，考虑预处理，对于每一个点，预处理出 $dep'_i$ 表示在第 $i$ 天，当前点到根的距离，因为我们有结论，在第 $i$ 天，当前点和祖先中最近的内向点的距离为 $i-1$ 天的距离 $\div 2$ 再对 $2$ 取 $\max$（上面已经说明），所以 $dep'_i$ 是好求的，这样 $p,q$ 的部分直接差分一下就搞定了
3. $v,x$ 的路径上没有内向点，$u,x$ 的路径上有内向点，同上。
4. $u,x$ 的路径上有内向点，$v,x$ 的路径上有内向点，同样的，我们求出 $u,x$ 路径上深度最小内向点 $p$，深度最大内向点 $q$，$v,x$ 路径上深度最小内向点 $r$，深度最大内向点 $s$，这些都可以树上倍增/预处理求出，路径拆为，$u$ 到 $q$，$s$ 到 $v$，$p$ 到 $q$，$r$ 到 $s$，$p$ 到 $r$，这些的求法我们在（2）里都已经给出过，于是就做完了。不可以直接求 $q,s$ 的距离的原因是我们不容易去掉 LCA 到根的贡献。

---

部分分参考做法：

- Subtask1：直接暴力求即可；
- Subtask2：上文基本已经给出做法，但在这种情况下因为链可以化为序列，所以可以用 ST 表/差分 维护。
- Subtask3：讨论一下，若询问的两个点均不是根，且根是内向点或者两个点都是内向点，答案为 $2$，否则为 $1$；
- Subtask4：上文已经给出完整做法。

---

参考代码：

::::warning{open}
代码仅供学习参考使用，严禁直接复制代码提交
::::

```cpp
#include<iostream>
#include<string>
#include<vector>
using namespace std;

const int maxn=1e5+10,lg=21,inf=1e9;
int n,q,Ifa[maxn][lg],fa[maxn][lg],dep[maxn],near[maxn];
string s;
vector<int> grp[maxn];

struct helper{
    int v;
    helper(){}
    helper(int x){ v=x; }
    helper operator()()const{
        if(v<=1)return {v};
        return {max((v+1)/2,2)};
    }
    int operator+(const int other)const{ return v+other; }
    int operator+(const helper other)const{ return v+other.v; }
    friend int operator+(const int left, const helper& right){ return left+right.v; }
    void operator+=(const int other){ v+=other; }
    void operator+=(const helper other){ v+=other.v; }
    friend void operator+=(int& left, const helper& right){ left+=right.v; }
    int operator-(const int other)const{ return v-other; }
    int operator-(const helper other)const{ return v-other.v; }
    friend int operator-(const int left, const helper& right){ return left-right.v; }
    void operator-=(const int other){ v-=other; }
    void operator-=(const helper other){ v-=other.v; }
    friend void operator-=(int& left, const helper& right){ left-=right.v; }
} Idep[maxn][lg];

void dfs(int cur, int pa){
    if(s[pa]=='I')Ifa[cur][0]=pa;
    else Ifa[cur][0]=Ifa[pa][0];
    if(s[cur]=='I')near[cur]=cur;
    else near[cur]=near[pa];
    for(int i=1;i<lg;i++)Ifa[cur][i]=Ifa[Ifa[cur][i-1]][i-1];
    dep[cur]=dep[pa]+1;
    Idep[cur][0]=dep[cur]-dep[Ifa[cur][0]];
    for(int i=1;i<lg;i++)Idep[cur][i]=Idep[cur][i-1]();
    for(int i=0;i<lg;i++)Idep[cur][i]+=Idep[Ifa[cur][0]][i];
    fa[cur][0]=pa;
    for(int i=1;i<lg;i++)fa[cur][i]=fa[fa[cur][i-1]][i-1];
    for(auto x:grp[cur])if(x!=pa)dfs(x,cur);
}
int lca(int x, int y){
    if(dep[x]<dep[y])swap(x,y);
    for(int i=lg-1;i>=0;i--)if(dep[fa[x][i]]>=dep[y])x=fa[x][i];
    if(x==y)return x;
    for(int i=lg-1;i>=0;i--)if(fa[x][i]!=fa[y][i])x=fa[x][i],y=fa[y][i];
    return fa[x][0];
}

int main(){
     cin>>n>>q>>s; s=" "+s;
     for(int i=1;i<n;i++){
         int u,v; cin>>u>>v;
         grp[u].push_back(v);
         grp[v].push_back(u);
     }
     dfs(1,0);
     while(q--){
         int u,v,T; cin>>u>>v>>T; T=min(T,lg-1);
         int x=lca(u,v);
         if(dep[near[u]]<dep[x]&&dep[near[v]]<dep[x]){
             int d=(dep[u]+dep[v]-2*dep[x]); int ans=inf;
             for(int i=1;i<=T;i++)d=(d+1)/2,ans=min(ans,d+i);
             cout<<ans<<endl;
         }else if(dep[near[u]]>=dep[x]&&dep[near[v]]>=dep[x]){
             int p=near[u],q=near[v],r=u,s=v; int Dp=dep[u]-dep[p],Dq=dep[v]-dep[q];
             for(int i=lg-1;i>=0;i--)if(dep[Ifa[r][i]]>=dep[x])r=Ifa[r][i];
             for(int i=lg-1;i>=0;i--)if(dep[Ifa[s][i]]>=dep[x])s=Ifa[s][i];
             helper Dr=dep[r]+dep[s]-2*dep[x];
             int ans=inf;
             for(int i=1;i<=T;i++){
                 Dp=(Dp+1)/2; Dq=(Dq+1)/2; Dr=Dr();
                 ans=min(ans,Dp+Dq+Dr+Idep[p][i]-Idep[r][i]+Idep[q][i]-Idep[s][i]+i);
             }
             cout<<ans<<endl;
         }else if(dep[near[u]]>=dep[x]){ // dep[near[v]]<dep[x]
             int p=near[u],r=u;
             for(int i=lg-1;i>=0;i--)if(dep[Ifa[r][i]]>=dep[x])r=Ifa[r][i];
             int Dp=dep[u]-dep[p],Dq=dep[v]+dep[r]-2*dep[x];
             int ans=inf;
             for(int i=1;i<=T;i++){
                 Dp=(Dp+1)/2; Dq=(Dq+1)/2;
                 ans=min(ans,Dp+Dq+Idep[p][i]-Idep[r][i]+i);
             }
             cout<<ans<<endl;
         }else{
             int q=near[v],s=v;
             for(int i=lg-1;i>=0;i--)if(dep[Ifa[s][i]]>=dep[x])s=Ifa[s][i];
             int Dp=dep[u]+dep[s]-2*dep[x],Dq=dep[v]-dep[q];
             int ans=inf;
             for(int i=1;i<=T;i++){
                 Dp=(Dp+1)/2; Dq=(Dq+1)/2;
                 ans=min(ans,Dp+Dq+Idep[q][i]-Idep[s][i]+i);
             }
             cout<<ans<<endl;
         }
     }
}
```
