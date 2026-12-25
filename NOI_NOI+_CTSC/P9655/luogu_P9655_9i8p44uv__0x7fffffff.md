给一个比较好写的做法，只需要普及的知识点就能做。

# 暴力
首先我们可以很容易地想到一个暴力思路：对于每个点求出以它为根的最大合法点集。

然后我们考虑如何去实现这个暴力。

令选定的根节点为 $u$ ，显然我们需要先求出 $u$ 到其子树内所有分支的最长路径，使得路径上所有点的点权能够按顺序组成一个合法的括号序列。我们可以在 DFS 时在最右链上维护一个栈来判断 $u$ 到当前点的路径上的括号序列是否合法，当栈为空时更新答案。

但有个问题是多条路径加起来会有重复部分，故需要对答案去重。

我们发现对于两条到根的路径 $v_1 \rightarrow u$ 和 $v_2 \rightarrow u$ ，它们的重复部分为 $\text{lca}(v_1,v_2) \rightarrow u$ ，我们可以在加上答案时减去这条路径与上一条路径的重复部分，这样能保证在任何时刻答案没有重复的部分。

```cpp
void dfs(int u,int fa){
    int opt=0;
    // 入栈
    if(c[s[h]]=='('&&c[u]==')') opt=1,bg[u]=s[h--];
    else s[++h]=u;
    if(!h){
        //更新答案
        ans[rt]+=dep[u]-dep[lca(last[bg[u]],u)];//last[rt]初值为rt
        last[rt]=u;//记录上一条路径
    }
    for(int v:g[u]){
        if(v==fa) continue;
        dfs(v,u);
    }
    //回溯
    if(opt) s[++h]=bg[u];
    else h--;
}
```

# 正解

暴力的时间复杂度为 $\Theta(n^2 \log n)$ ，显然是过不了的，接下来我们考虑怎么去优化暴力。

暴力中对于固定右端点的括号序列，是能被多个根节点作为左端点更新到的，我们可以尝试让每个节点作为右端点只被一个左端点更新。

我们发现，对于两个合法的括号序列 $A,B$ ，它们拼接起来的括号序列 $AB$ 也是括号序列。反过来，一个括号序列可能是由多个括号序列拼接而成，这意味着这样的括号序列在本题中能被它所有的子括号序列的左端点更新，一种可行优化方向是让一个括号序列的答案由它的子括号序列的答案加起来得到，这样就能避免让一个右端点被多次更新。

我们只对形如 $(A)$ 的括号序列统计答案，这样就能让每个右端点只与一个左端点匹配。

接下来考虑如何将这些答案拼起来。

我们可以使用树形 DP 统计答案。

令 $\text{bg}_u$ 表示 $u$ 对应的左端点的编号， $\text{cnt}_u$ 表示以 $u$ 为根的最大合法子集的节点数量，其中所有叶子节点到根的路径上的括号序列只能是形如 $(A)$ 的。

定义： $f(i)$ 表示以 $u$ 为根的最大合法子集的节点数量。

显然刷表更方便： $f(u) \xrightarrow{\sum} f(\text{bg}_{\text{fa}_u})$ 

其中 $\text{fa}_u$ 表示 $u$ 的父亲。

边界： $f(u)=\text{cnt}_u$ 

我们在代码中可以直接在 $\text{cnt}$ 数组上转移，转移过程中统计最大值即可，这样这道题就做完了。

我们来计算一下时间复杂度：有 $\Theta(n)$ 量级的点会被统计，每次统计需在线求 LCA ，则统计时间复杂度为 $\Theta(n \log n)$ ，最后的树形 DP 时间复杂度为 $\Theta(n)$ ，故总时间复杂度为 $\Theta(n \log n)$ ，可通过此题。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
int n,s[N],h,bg[N],dep[N],cnt[N],ans,f[21][N],last[N];
char c[N];
vector<int> g[N];
//预处理深度，父亲
void dfs(int u,int fa){
    int opt=0;
    for(int v:g[u]){
        if(v==fa) continue;
        dep[v]=dep[u]+1;
        f[0][v]=u;
        dfs(v,u);
    }
}
//在线LCA
int lca(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    int d=dep[u]-dep[v];
    for(int i=0;i<=20;i++) if((d>>i)&1) u=f[i][u];
    if(u==v) return u;
    for(int i=20;i>=0;i--) if(f[i][v]!=f[i][u]) v=f[i][v],u=f[i][u];
    return f[0][u];
}
//统计
void dfs1(int u,int fa){
    int opt=0;
    if(c[s[h]]=='('&&c[u]==')'){
        opt=1,bg[u]=s[h--];
        cnt[bg[u]]+=dep[u]-dep[lca(last[bg[u]],u)];
        last[bg[u]]=u;
    }
    else s[++h]=u;
    for(int v:g[u]){
        if(v==fa) continue;
        dfs1(v,u);
    }
    if(opt) s[++h]=bg[u];
    else h--;
}
//刷表
void dfs2(int u,int fa){
    for(int v:g[u]){
        if(v==fa) continue;
        dfs2(v,u);
        cnt[bg[u]]+=cnt[v];
    }
    ans=max(ans,cnt[u]);
}
int main(){
    cin.tie(0);
    cout.tie(0);
    ios::sync_with_stdio(0);
    cin >> n;
    for(int i=1;i<=n;i++) cin >> c[i],last[i]=i;
    for(int i=1,u,v;i<n;i++){
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1,0);
    for(int i=1;i<=20;i++) for(int j=1;j<=n;j++) f[i][j]=f[i-1][f[i-1][j]];
    dfs1(1,0);
    for(int i=1;i<=n;i++) if(cnt[i]) cnt[i]++; //还要加上自己
    dfs2(1,0);
    cout << ans;
    return 0;
}
```
