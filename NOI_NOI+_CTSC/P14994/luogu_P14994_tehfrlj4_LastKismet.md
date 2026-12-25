首先考虑非简单路的影响。首先直接往回走就抵消了没有用。考虑走了一个环，回到第一次进环的位置是有用的，相当于到一个点之后额外跑了一圈，但再次之后不应再走这个环，否则等价于反向走到那里。

也就是说，我们可以考虑先求出二点不经过环的简单路径，然后再看可能经过的环。然后我们发现，由于来回路径代价会抵消，每条简单路径都可以任意选择一些环经过。

于是先拉出一棵生成树对每个点维护到根路径异或和 $d$，然后对每条非树边 $(x,y,w)$ 将其产生的回路贡献 $d_x\oplus d_y\oplus w$ 插入线性基，于是两点间异或最短路即为 $d_x\oplus d_y$ 放进线性基跑能得到的最小值。

然后考虑这题咋做。

记 $f(x)$ 表示 $x$ 放进线性基里能跑出来的最小值，所求即为 $\sum_u\sum_vf(d_u\oplus d_v)$。然后有结论 $f(x\oplus y)=f(x)\oplus f(y)$。逐位分讨证明：

* 若 $x=y$，则 $x\oplus y=0$，则 $f(x)\oplus f(y)=0=f(x\oplus y)$。
* 若 $x=1,y=0$，则 $f(x)\oplus f(y)=f(x)=f(x\oplus y)$。

于是所求即为 $\sum_u\sum_vf(d_u)\oplus f(d_v)$。逐位处理，对每位统计有几个一和几个零即可。
```cpp
il void MAIN(){
    cin>>n>>m;
    sto struct edge{int a,b,c;}es[N];
    rep(i,1,m)cin>>es[i].a>>es[i].b>>es[i].c;
    sto struct DSU{
        int fa[N];
        int find(int x){if(fa[x]!=x)fa[x]=find(fa[x]);return fa[x];}
        void merge(int a,int b){a=find(a),b=find(b),fa[a]=b;}
        bool same(int a,int b){return find(a)==find(b);}
    }dsu;
    rep(i,1,n)dsu.fa[i]=i;
    sto vec<int> cs[N];
    sto vec<pii> g[N];
    rep(i,1,m)if(dsu.same(es[i].a,es[i].b)){
        cs[es[i].a].pub(i);
    }else{
        dsu.merge(es[i].a,es[i].b);
        g[es[i].a].pub({es[i].b,es[i].c});
        g[es[i].b].pub({es[i].a,es[i].c});
    }
    sto int vis[N];
    mint ans;
    def(solve,int x)->void{
        sto int d[N];vec<int> vc,ds;
        def(dfs,int x,int fa)->void{
            ds.pub(x);vis[x]=1;
            for(auto i:cs[x])vc.pub(i);
            for(auto [y,w]:g[x])if(y!=fa)d[y]=d[x]^w,run(self,y,x);
        };run(dfs,x,x);
        sto struct XXJ{
            int bas[T];
            void insert(int x){
                per(t,T-1,0)if(x>>t&1)
                    if(bas[t])x^=bas[t];
                    else{bas[t]=x;break;}
            }
            int query(int x){
                per(t,T-1,0)if((x>>t&1)&&bas[t])x^=bas[t];
                return x;
            }
        }xxj;repl(i,0,T)xxj.bas[i]=0;
        for(auto c:vc)xxj.insert(d[es[c].a]^d[es[c].b]^es[c].c);
        sto int f[N];
        sto ll c[T][2];memset(c,0,sizeof c);
        for(auto x:ds){
            f[x]=xxj.query(d[x]);
            repl(t,0,T)++c[t][f[x]>>t&1];
        }
        repl(t,0,T)ans+=(mint)c[t][0]*c[t][1]*2*qpow(2,t);
    };rep(i,1,n)if(!vis[i])run(solve,i);
    put(ans);
}
```
