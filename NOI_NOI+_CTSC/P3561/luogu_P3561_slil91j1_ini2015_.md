竞赛图的性质，好牛啊。

### 结论 1
> 对于一个竞赛图 $G$，其缩点后的 DAG 为链状，前面的点向后面的每个点都有连边。
### 结论 2
> 对于一个竞赛图 $G$，我们记每个点缩点后所在的 scc 的拓扑序为 $tp_i$，节点的入度为 $d_i$，那么
>
> $$tp_u<tp_v\rArr d_u<d_v$$
### 结论 3
> 对于一个竞赛图 $G$，我们记 scc 的个数为 $k$，节点的入度为 $d_i$，把节点按照度数大小排序，那么
>
> $$k=\sum_{i=0}^n\Big[\sum_{j=1}^id_j=\binom{i}{2}\Big]$$
>
> 且所有符合条件的 $i$ 把图划分成若干个 scc。
### 结论 4
> 竞赛图必有哈密顿通路，竞赛图的 scc 内部必有哈密顿回路。

我们对后两个结论给出证明。
::::info[结论 3 证明]
下文所说的点的编号指的是，按照度数排序后点的编号。

由结论 2，我们一个区间 $[1,x]$ 必然包含若干个整的 scc 和一个（可能）不完整的 scc。

显然如果 scc 是完整的，那么我们认为 $x$ 对答案有贡献。

$x$ 有贡献时，$\sum_{i=1}^x d_u=\binom x 2$ 显然成立。

若 $\sum_{i=1}^x d_u=\binom x 2$，显然区间内部连边已经有 $\binom x 2$ 条，若 scc 不完整，那么外部必然向 $[1,x]$ 内有连边，因此 scc 必然是完整的。

那么上述条件是充要的，我们也就证明了结论 3。
::::
::::info[结论 4 证明]
我们先证明竞赛图必存在哈密顿通路。

增量法，维护一个序列 $Q$，每次加入一个点 $u$，记 $Q$ 的开头和结尾分别是 $Q_h,Q_t$。

假如 $Q_t\to u$ 的边存在，那么我们把 $u$ 放到 $Q$ 的末尾。

假如 $u\to Q_h$ 的边存在，那么我们把 $u$ 放到 $Q$ 的开头。

否则必然存在一个 $Q_i\to u,u\to Q_{i+1}$，此时可以把 $u$ 插到 $Q_i,Q_{i+1}$ 中间。

这样我们就成功证明了哈密顿通路的存在性。

考虑找到哈密顿回路。

我们找到一个哈密顿通路 $Q$，我们先找到最后一个 $x$ 使得 $x\to Q_h$ 的边存在。这样我们初始有一个 $(Q_h,x)$ 的环。

增量法，每次扩展一个位置 $u$，在这个过程中，我们维护 $Q_h,Q_t,L_t$ 这三个变量，分别表示环的起点，环的终点，链的终点，这里链的含义我们稍后解释。此处的环起点和终点指的是，在当前我们存在一个环从 $Q_h$ 开始，走到 $Q_t$，最后存在一条 $Q_t\to Q_h$ 的边。但这里 $Q_t\to Q_h$ 的边我们并不立刻建出来，因为其在增加 $u$ 的时候环可能会拓展。 

如果 $u\to Q_h$ 的边存在，我们直接把 $Q_t$ 赋成 $u$ 即可。

否则我们找到 $Q_h$ 后第一个 $v$ 使得 $u\to v$ 的路径存在。

这样我们构造一个回路，使得 $v$ 的前驱 $pre$ 指向 $u$（显然这条边存在，不然与 $v$ 是第一个这一条件矛盾），$u$ 指向 $v$，然后循环移位把 $Q_h$ 移到 $v$ 即可。

但是你注意我们也可能找不到 $v$，这个时候怎么处理呢？

在这种情况下，我们在原来的环的基础上维护一条链 $L$，把这个链伸出去即可，也即只更新 $L_t\gets u$。

把每个点都加进去，这样就找到了一个哈密顿回路。
::::
回到原题。

我们利用结论 3 缩点，对于每个 scc 内部求出一个哈密顿回路。

每个点作为起点的最长哈密顿路径，就是在 scc 内部跑一个哈密顿回路，然后跳到下一个 scc，直到到达终点。

构造方式沿用结论 4 里面的证明，用链表维护即可，时间复杂度 $O(n^2)$。
::::info[code]
```
const int N=2e3+5,inf=1e9+7;
int n,m,T;
int e[N][N];
int dg[N],id[N];
bool cmp(int x,int y){return dg[x]<dg[y];}
int nx[N];
void get(int l,int r){
    if(l==r){nx[id[l]]=id[l]; return ;}
    int hh=id[l],tt=id[l];
    for(int i=l+1;i<=r;i++){
        int u=id[i];
        if(e[u][hh])nx[u]=hh,hh=u;
        else if(e[tt][u])nx[tt]=u,tt=u;
        else for(int v=hh;v!=tt;v=nx[v])if(e[v][u]&&e[u][nx[v]]){nx[u]=nx[v],nx[v]=u; break;}
    }
    int qt=-1; for(int i=hh;i;i=nx[i])if(e[i][hh])qt=i;
    tt=qt;
    while(1){
        int v=nx[qt],x=hh,y,f=0;
        if(!v){nx[tt]=hh; return ;}
        if(e[v][hh]){tt=qt=v; continue; }
        while(!e[v][x])f|=(x==tt),y=x,x=nx[x];
        if(f){qt=nx[qt]; continue;}
        nx[y]=nx[tt],nx[tt]=hh,hh=x,tt=qt=v;
    }
}
bool vis[N];
int iv[N];
int main(){
    n=read();
    for(int i=1;i<=n;i++)
        for(int j=1;j<i;j++)
            e[j][i]=read(),e[i][j]=1^e[j][i];
    for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)dg[i]+=e[i][j];
    for(int i=1;i<=n;i++)id[i]=i; sort(id+1,id+1+n,cmp);
    for(int i=1;i<=n;i++)iv[id[i]]=i;
    int ct=0,las=1;
    for(int i=1;i<=n;i++){
        ct+=dg[id[i]];
        if(ct==i*(i-1)/2)get(las,i),las=i+1;
    }
    for(int i=1;i<=n;i++){
        vector<int> seq;
        int u=i,jp=n+1; memset(vis,0,sizeof vis);
        for(;u;u=id[jp-1])
            while(!vis[u])vis[u]=1,seq.pb(u),chkmin(jp,iv[u]),u=nx[u];
        printf("%d ",(int)seq.size());
        for(int v:seq)printf("%d ",v); printf("\n");
    }
    return 0;
}
//  Think twice,code once
```
::::
