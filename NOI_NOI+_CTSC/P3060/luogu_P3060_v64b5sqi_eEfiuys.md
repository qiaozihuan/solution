#### P3060 [USACO12NOV] Balanced Trees G 题解 by aqx_AK_xyf

Update: 修复了加粗的渲染问题。

**这是一个 $O(n)$ 的超好写做法。**

我们先考虑序列上的问题：一个括号序列，求子段嵌套层数最大值。

如果我们把左括号看作 $1$，右括号看作 $-1$，那嵌套层数就是该子段的前缀和最大值。

后文所述子段、前缀、后缀均包括空串。

设 $l$ 表示某子段中左括号个数，$r$ 表示某子段中右括号个数。

定义“左准合法序列”为：对于任意前缀，都有 $l \ge r$ 的括号序列；相应地，定义“右准合法序列”为：对于任意后缀，都有 $r \ge l$ 的括号序列。

设 $f_i$ 表示以 $i$ 结尾的所有串中 $l-r$ 的最大值，$g_i$ 表示以 $i$ 开始的所有串中 $r-l$ 的最大值（$f_0=g_{n+1}=0$）。

**引理 1：**$f_i$ 所对应的串，一定是“左准合法序列”。

证明：如果不是，则删掉这个 $l<r$ 的前缀能让 $f_i$ 变大。

同理，$g_i$ 所对应的串，一定是“右准合法序列”。

**引理 2**：对于任意整数 $0 \le x \le f_i$，总存在一段以 $i$ 结尾的后缀 $s$，使得 $l-r=x$，且 $s$ 是“左准合法序列”。

证明：设 $t$ 是从 $i$ 开始往前添加括号，第一次有 $l-r=x$ 时（即最短）的后缀。显然 $t$ 一定存在，因为 $l-r$ 在这个过程中不会跳过某个值。而 $t$ 也一定是“左准合法序列”，理由如下：假设它不是“左准合法序列”，则找到某 $r>l$ 的前缀，删掉后的 $t'$ 有 $l-r>x$，那么从空串变成 $t'$ 的过程中就有更早的 $l-r=x$，于是 $t$ 不是最短的，矛盾，原命题得证。

对于 $g_i$ 同理。

**引理 3**：设 $t_1$ 为“左准合法序列”，$t_2$ 为“右准合法序列”，把 $t_1$ 和 $t_2$ 拼起来得到的 $t$ 有 $l=r$，则 $t$ 为合法括号序列。

证明：假设 $t$ 存在某前缀使得 $r>l$。若它是 $t_1$ 的前缀，矛盾。否则，剩余的后缀是 $t_2$ 的后缀，且 $l>r$，矛盾。

**引理 4**：对于所有包含 $i$ 的合法括号序列 $s$，设其以 $i$ 结尾的一段前缀的 $l-r=x$，则 $x$ 的最大值为 $\min(f_i,g_{i+1})$。

证明：由定义得，$x \le f_i$。由于合法括号序列有 $l=r$，因此 $x \le g_{i+1}$。不妨 $f_i \le g_{i+1}$。设 $f_i$ 对应的串为 $t_1$。由引理 1 得，$t_1$ 是“左准合法序列”。由引理 2 得，存在以 $i+1$ 开始的串 $t_2$，满足 $t_2$ 的 $r-l$ 等于 $f_i$。由引理 $3$ 得，把 $t_1$ 和 $t_2$ 拼起来就得到了一个合法括号序列，因此 $x$ 能取到 $f_i$。

于是答案就是 $\max_{i=0}^n\min(f_i,g_{i+1})$。至于 $f$ 和 $g$，扫两遍就好了。

对于树上的问题，“以 $i$ 结尾”和“以 $i$ 开始”就相当于，以 $i$ 为端点，子树内和子树外。由于树上的序列没有方向，因此子树内和子树外都要求 $l-r$ 和 $r-l$ 的最大值。这个可以先 dfs 一遍求子树内，再 dfs 一遍求子树外。

**Code**

```cpp
void MAX(int &a,int b){a=max(a,b);}
int n,rt,ans;
char s[N];
vector<int>g[N];
int imxr[N],imxl[N],omxr[N],omxl[N];
void dfs1(int u,int fa){
    for(int v:g[u]){
        if(v==fa)continue;
        dfs1(v,u);
        MAX(imxr[u],imxr[v]),MAX(imxl[u],imxl[v]);
    }
    if(s[u]=='(')imxr[u]--,imxl[u]++;
    else imxl[u]--,imxr[u]++;
    MAX(imxr[u],0),MAX(imxl[u],0);
}
void dfs2(int u,int fa){
    int mxr=0,mxl=0;
    for(int v:g[u]){
        if(v==fa)continue;
        omxr[v]=omxr[u],omxl[v]=omxl[u];
        MAX(omxr[v],mxr),MAX(omxl[v],mxl);
        MAX(mxr,imxr[v]),MAX(mxl,imxl[v]);
    }
    reverse(g[u].begin(),g[u].end());
    mxr=0,mxl=0;
    for(int v:g[u]){
        if(v==fa)continue;
        MAX(omxr[v],mxr),MAX(omxl[v],mxl);
        MAX(mxr,imxr[v]),MAX(mxl,imxl[v]);
    }
    reverse(g[u].begin(),g[u].end());
    for(int v:g[u]){
        if(v==fa)continue;
        if(s[u]=='(')omxr[v]--,omxl[v]++;
        else omxl[v]--,omxr[v]++;
        dfs2(v,u);
    }
}
void solve(){
    cin>>n;
    for(int i=2,fa;i<=n;i++)cin>>fa,g[fa].push_back(i);
    for(int i=1;i<=n;i++)cin>>s[i];
    dfs1(1,0),dfs2(1,0);
    for(int i=1;i<=n;i++){
        MAX(ans,min(imxl[i],omxr[i]));
        MAX(ans,min(omxl[i],imxr[i]));
    }
    cout<<ans<<'\n';
}
```
