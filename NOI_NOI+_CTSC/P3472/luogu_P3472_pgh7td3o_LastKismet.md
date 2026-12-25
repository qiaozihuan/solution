# Sol
好凶残的题面。

我们按瞄准关系连边，那么就会连出一个基环树森林。

最大的死亡人数是简单的，考虑对于链，除了链头，其余人均可死亡。对于环，如果没有外链指向这个环，那么环内必须活一个人，否则整个环都可以死亡。（令被某条链指向的节点活到最后，然后被那条链的末节点击毙。）

简化之后，就是原图缩点后入度为 $0$ 的节点数。记得特判自环。

然后是最小死亡人数，这个稍微复杂一点。

首先我们需要明确，所有点的优先级一致。也就是说，由于每个点都有一条出边，因此他们之间其实价值相等。

考虑贪心，从那些必然活着的点开始，令其杀死其指向的点，然后其指向的点就不开枪了。这样是对的是因为，其指向的点至少指向一个其他节点，且在当前点活着的情况下这个点必死，而其指向的点同样满足这个性质，一直递推下去直到指向另一个必死的点，因此这里先把指向的点杀死是不劣的。

考虑拓扑。特殊的，对于一个必死的节点，无论其是否还有父节点，都将其入队，相当于把环拆开了。

最后会剩下一些独立的环，一个大小为 $n$ 的环至少死亡 $\lceil\frac{n}{2}\rceil$ 人，统计即可。

# Code
```cpp
int n;
int nxt[N];
int ind[N];

int dcnt;
int dfn[N],low[N];
stack<int> stk;
bool ins[N];
int scc[N],scnt;
int IND[N];
void tarjan(int now){
    low[now]=dfn[now]=++dcnt;stk.push(now);ins[now]=1;
    if(!dfn[nxt[now]]){
        tarjan(nxt[now]);
        chmin(low[now],low[nxt[now]]);
    }else if(ins[nxt[now]])chmin(low[now],dfn[nxt[now]]);
    if(low[now]>=dfn[now]){
        ++scnt;
        while(1){
            int tp=stk.top();stk.pop();ins[tp]=0;
            scc[tp]=scnt;
            if(tp==now)break;
        }
    }
}

int ans1,ans2;

bool bs[N];
bool vis[N];
queue<int> q;
int siz;
void dfs(int now){
    ++siz;vis[now]=1;
    if(!vis[nxt[now]])dfs(nxt[now]);
}
void topo(){
    rep(i,1,n)if(!ind[i])q.push(i);
    while(!q.empty()){
        int now=q.front();q.pop();vis[now]=1;
        if(!bs[nxt[now]]&&!bs[now]){
            bs[nxt[now]]=1;
            q.push(nxt[now]);
        }else if(!bs[nxt[now]])if(!--ind[nxt[now]])q.push(nxt[now]);
    }
    rep(i,1,n)ans1+=bs[i];
    rep(i,1,n)if(!vis[i]){
        siz=0;
        dfs(i);
        ans1+=siz+1>>1;
    }
}

inline void Main(){
    read(n);
    rep(i,1,n)read(nxt[i]),++ind[nxt[i]];
    rep(i,1,n)if(!dfn[i])tarjan(i);
    rep(i,1,n)if(scc[i]!=scc[nxt[i]])++IND[scc[nxt[i]]];
    ans2=n;
    rep(i,1,scnt)if(!IND[i])--ans2;
    rep(i,1,n)if(nxt[i]==i&&ind[i]==1)++ans2;
    topo();
    put(ans1,' '),put(ans2);
}
```
