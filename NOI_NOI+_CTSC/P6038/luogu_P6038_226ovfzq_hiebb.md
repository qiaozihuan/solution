出题人一定要会出题，出题人出的一定要是题，出题人一定要是人！！！

---

发现或操作是具有单调性的，因此考虑倍增，预处理每个节点跳 $2^j$ 步能到达的节点和跳到的节点的或值，然后直接倍增就可以了。

```cpp
int query(int x){
    if(w[x]>=k) return dep[x];
    int s=w[x];
    for(int i=LG-1;~i;i--) if(anc[x][i]&&(s|val[x][i])<k) s|=val[x][i],x=anc[x][i];
    return dep[x]-1;
}
void dfs(int x,int fa){
    anc[x][0]=fa,val[x][0]=w[fa],dep[x]=dep[fa]+1;
    for(int i=1;i<LG;i++) anc[x][i]=anc[anc[x][i-1]][i-1],val[x][i]=val[x][i-1]|val[anc[x][i-1]][i-1];
    for(int y:g[x]) dfs(y,x);
}
```

这不是水题吗，怎么提交数量：通过数量还这么低，看我[一发过](https://www.luogu.com.cn/record/311904489)。

怎么 Subtask 2  $n\le10^6$、是一条链、空间限制 $128MB$，倍增会跑满，就 MLE 了。

那没招了，把跳 $2^j$ 步改成 $K^j$ （$K$ 为常数）步，然后跳的时候一个 $j$ 枚举 $K$ 次即可。这里 $K=8$ 可以过。

时间复杂度 $O(Kn\log_Kn)$，空间复杂度 $O(n\log_Kn)$。

```cpp
int query(int x){
    if(w[x]>=k) return dep[x];
    int s=w[x];
    for(int i=LG-1;~i;i--) for(int j=0;j<K;j++) if(anc[x][i]&&(s|val[x][i])<k) s|=val[x][i],x=anc[x][i];
    return dep[x]-1;
}
void dfs(int x,int fa){
    anc[x][0]=fa,val[x][0]=w[fa],dep[x]=dep[fa]+1;
    for(int i=1;i<LG;i++){
        anc[x][i]=anc[x][i-1],val[x][i]=val[x][i-1];
        for(int j=1;j<K;j++) val[x][i]|=val[anc[x][i]][i-1],anc[x][i]=anc[anc[x][i]][i-1];
    }
    for(int i=head[x];i;i=nxt[i]) dfs(to[i],x);
}
```
