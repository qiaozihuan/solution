先考虑对单个串怎么算贡献，最朴素的暴力是在 dfs 的过程中记一个 $f$ 表示目前匹配到第 $i$ 位的最多已匹配个数，然后每次转移对应数字所在的位置。

上述做法每次只匹配了一个字符，很不优，由于本题要求原串是树上链的子串，不妨每次匹配一整个字符串，把原串哈希，每次检查每个节点到根的对应长度路径是否能匹配上，能的话就转移，复杂度是平方的。

优化后的做法需要每次询问都对树上路径哈希一遍，很不优。一个经典结论是和为 $n$ 的正整数集合大小是 $O(\sqrt n)$ 的，于是我们可以判掉重复字符串，然后对每种长度跑上述算法，因为每个节点最多只能匹配一个对应长度的字符串，时间复杂度 $O(n\sqrt n)$。

哈希写个好点的，不然有概率被卡。


```cpp
void dfs(int x,int fa,int w,int len){
    dep[x]=dep[fa]+1;buc[dep[x]]=a[x];
    if(dep[x]>len)Dec(w,buc[dep[x]-len]),w=mul(w,ipw[1]),Add(w,mul(pw[len-1],a[x]));
    else Add(w,mul(pw[dep[x]-1],a[x]));
    int flag=0,flag2=0;
    if(t.count(w)){
        int id=t[w];
        if(dep[g[id]]<=dep[x]-len)flag2=g[id],g[id]=x,f[id]++,ans[id]=max(ans[id],f[id]),flag=id;
    }
    for(auto v:e[x])if(v!=fa)dfs(v,x,w,len);
    if(flag)g[flag]=flag2,f[flag]--;
}

void solve(){
    int n=read(),q=read();
    For(i,1,n)a[i]=read(),e[i].clear();
    For(i,1,n-1){
        int u=read(),v=read();
        e[u]+=v;e[v]+=u; 
    }
    For(i,1,q){
        L[i]=read();s[i].resize(L[i]+1);f[i]=g[i]=ans[i]=fl[i]=0;
        For(j,1,L[i])s[i][j]=read();Q[i]=mp(L[i],i);
    }
    sort(Q+1,Q+q+1);
    for(int i=1,j=1;i<=q;i=j+1,j=i){
        while(j+1<=q && Q[j+1].fi==Q[i].fi)j++;t.clear();
        For(k,i,j){
            int Hash=0,id=Q[k].se;
            For(l,1,L[id])Hash=pls(Hash,mul(s[id][l],pw[l-1]));
            if(t.count(Hash))fl[id]=t[Hash];
            else t[Hash]=Q[k].se;
        }
        dfs(1,0,0,Q[i].fi);
    }
    For(i,1,q)write((fl[i]?ans[fl[i]]:ans[i])),putchar('\n');
}
```
