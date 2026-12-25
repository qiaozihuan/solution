被删除点的必要条件是作为割点存在着。考虑建圆方树，那么相当于每次选了一些方点找他们导出子图状物上的圆点信息，无效化方点放缩一下就是统计这些点导出子图状物上所有点的信息。注意到 $\sum q\le 2\times 10^5$，于是树剖暴力找即可，每次临时把关键点权改作无效值，利用经典 trick 按 dfn 排序相邻求值即可。

然后就做完了。板且没多难写，为啥能放公开赛 T4。

```cpp
void MAIN(){
	// #define MultiTasks
    const int N=1e5+5;
    sto int n,m;read(n,m);
    sto ll a[N<<1];rep(i,1,n)read(a[i]);
    sto vec<int> g[N];rep(i,1,m){sto int x,y;read(x,y);g[x].pub(y),g[y].pub(x);}
    sto int dcnt,dfn[N<<1],low[N];
    sto int scnt;sto vec<int> scc[N];
    sto int stk[N],top;
    sto def(tarjan,int x,int fa)->void{
        dfn[x]=low[x]=++dcnt,stk[++top]=x;
        for(auto y:g[x])
            if(!dfn[y]){
                tarjan(y,x),chmin(low[x],low[y]);
                if(low[y]>=dfn[x]){
                    ++scnt;
                    while(1){
                        scc[scnt].pub(stk[top--]);
                        if(stk[top+1]==y)break;
                    }scc[scnt].pub(x);
                }
            }else chmin(low[x],dfn[y]);
    };tarjan(1,0);
    sto vec<int> G[N<<1];rep(i,1,scnt)for(auto j:scc[i])G[i+n].pub(j),G[j].pub(i+n);
    sto int sz[N<<1],son[N<<1],fa[N<<1],tp[N<<1],dp[N<<1];
    sto def(dfs0,int x)->void{
        dp[x]=dp[fa[x]]+1,sz[x]=1;for(auto y:G[x])if(y!=fa[x]){
            fa[y]=x;dfs0(y);sz[x]+=sz[y];
            if(sz[y]>sz[son[x]])son[x]=y;
        }
    };dfs0(1);
    sto int to[N<<1];
    sto def(dfs1,int x,int top)->void{
        dfn[x]=++dcnt,to[dcnt]=x;tp[x]=top;
        if(son[x])dfs1(son[x],top);
        for(auto y:G[x])if(y!=fa[x]&&y!=son[x])dfs1(y,y);
    };dcnt=0,dfs1(1,1);
    sto struct{
        ll mnn[N<<3],sum[N<<3];
        void build(int x=1,int l=1,int r=1){
            if(x==1)r=n+scnt;
            if(l==r)return mnn[x]=(to[l]<=n?a[to[l]]:INF),sum[x]=(to[l]<=n?a[to[l]]:0),void();
            int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
            mnn[x]=min(mnn[x<<1],mnn[x<<1|1]),sum[x]=sum[x<<1]+sum[x<<1|1];
        }
        void modify(int k,ll v,int x=1,int l=1,int r=1){
            if(x==1)r=n+scnt;
            if(l==r)return mnn[x]=sum[x]=v,void();
            int m=l+r>>1;k<=m?modify(k,v,x<<1,l,m):modify(k,v,x<<1|1,m+1,r);
            mnn[x]=min(mnn[x<<1],mnn[x<<1|1]),sum[x]=sum[x<<1]+sum[x<<1|1];
        }
        ll qmin(int lq,int rq,int x=1,int l=1,int r=1){
            if(x==1)r=n+scnt;
            if(lq<=l&&r<=rq)return mnn[x];
            int m=l+r>>1;ll res=INF;
            if(lq<=m)chmin(res,qmin(lq,rq,x<<1,l,m));
            if(m<rq)chmin(res,qmin(lq,rq,x<<1|1,m+1,r));
            return res;
        }
        ll qsum(int lq,int rq,int x=1,int l=1,int r=1){
            if(x==1)r=n+scnt;
            if(lq<=l&&r<=rq)return sum[x];
            int m=l+r>>1;ll res=0;
            if(lq<=m)res+=qsum(lq,rq,x<<1,l,m);
            if(m<rq)res+=qsum(lq,rq,x<<1|1,m+1,r);
            return res;
        }
    }seg;seg.build();
    auto lca=[&](int a,int b){
        while(tp[a]!=tp[b]){
            if(dp[tp[a]]>dp[tp[b]])swap(a,b);
            b=fa[tp[b]];
        }return dp[a]<dp[b]?a:b;
    };
    auto qsum=[&](int a,int b){
        ll res(0);
        while(tp[a]!=tp[b]){
            if(dp[tp[a]]>dp[tp[b]])swap(a,b);
            res+=seg.qsum(dfn[tp[b]],dfn[b]),b=fa[tp[b]];
        }if(dp[a]>dp[b])swap(a,b);
        if(a!=b)res+=seg.qsum(dfn[a]+1,dfn[b]);
        return res;
    };
    auto qmin=[&](int a,int b){
        ll res(INF);
        while(tp[a]!=tp[b]){
            if(dp[tp[a]]>dp[tp[b]])swap(a,b);
            chmin(res,seg.qmin(dfn[tp[b]],dfn[b])),b=fa[tp[b]];
        }if(dp[a]>dp[b])swap(a,b);
        chmin(res,seg.qmin(dfn[a],dfn[b]));
        return res;
    };
    sto int t;read(t);while(t--){
        sto int op;read(op);
        if(op==1){
            sto int q;read(q);vec<int> d(q);repl(i,0,q)read(d[i]);
            for(auto i:d)seg.modify(dfn[i],INF);
            sort(d.begin(),d.end(),[&](int a,int b){return dfn[a]<dfn[b];});d.pub(d[0]);
            ll res(INF);repl(i,0,q)chmin(res,qmin(d[i],d[i+1]));put(res<INF?res:-1);
            for(auto i:d)seg.modify(dfn[i],a[i]);
        }else if(op==2){
            sto int q;read(q);vec<int> d(q);repl(i,0,q)read(d[i]);
            sto int b[N];for(auto i:d)b[i]=a[i],seg.modify(dfn[i],a[i]=0);
            sort(d.begin(),d.end(),[&](int a,int b){return dfn[a]<dfn[b];});d.pub(d[0]);
            ll res(0);repl(i,0,q)res+=qsum(d[i],d[i+1]);res>>=1,res+=a[lca(d[0],d[q-1])];put(res?res:-1);
            for(auto i:d)seg.modify(dfn[i],a[i]=b[i]);
        }else{sto int u,k;read(u,k);seg.modify(dfn[u],k);a[u]=k;}
    }
}
```
