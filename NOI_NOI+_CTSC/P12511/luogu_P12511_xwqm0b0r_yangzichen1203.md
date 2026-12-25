树分块。

随机撒点树分块，然后对点建虚树以保证块无交。

- 整块对整块：预处理出第一棵树的块的到根链包含了多少个第二棵树的一个块的点，修改时扫一遍第二棵树所有块，查询时查询到根链的块。
- 整块对散块：在第一棵树上打标记，查询时在第一棵树上找到块位置加。
- 散块对整块：修改时加在第二棵树上找到块位置。
- 散块对散块：直接加在点上。

时间复杂度：$O(m\sqrt n)$。

卡常：撒 $1500$ 个点，最慢点 5.56 s。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 200005
#define MAXM 18
#define MAXB 1200
#define MAXBS (MAXB*2+5)
int n,m;
unsigned long long a[MAXN];
random_device rd;
mt19937 Rand(rd());
class Block{
    private:
        int B;
        vector<int> e[MAXN];
        int fa[MAXN],dep[MAXN],dfn[MAXN],id=0;
        int st[MAXM][MAXN],lg[MAXN];
        void dfs(int u,int f){
            fa[u]=f;
            dfn[u]=++id;
            dep[u]=dep[f]+1;
            st[0][id]=f;
            for(int v:e[u]){
                if(v==f) continue;
                dfs(v,u);
            }
        }
        inline int get(int x,int y){
            return dfn[x]<dfn[y]?x:y;
        }
        inline int LCA(int x,int y){
            if(x==y) return x;
            x=dfn[x];y=dfn[y];
            if(x>y) swap(x,y);
            x++;
            int k=lg[y-x+1];
            return get(st[k][x],st[k][y-(1<<k)+1]);
        }
        bool is[MAXN];
        bool vis[MAXN];
        void fill(int u){
            int cnt=0;
            for(int v:e[u]){
                if(v==fa[u]) continue;
                fill(v);
                vis[u]|=vis[v];
                cnt+=vis[v];
            }
            if(cnt>1&&!is[u]){
                is[u]=1;
                B++;
            }
            vis[u]|=is[u];
        }
        int bel[MAXN],pos[MAXBS],bfa[MAXBS],bid=0;
        int in[MAXN];
        vector<int> has[MAXBS];
        unsigned long long val[MAXN],sum[MAXBS];
        void block(int u,int top){
            if(is[u]){
                bid++;
                bfa[bid]=top;
                pos[bid]=u;
                top=bid;
            }
            bel[u]=top;
            for(int v:e[u]){
                if(v==fa[u]) continue;
                block(v,top);
            }
        }
        vector<int> g[MAXBS];
        int f[MAXBS][MAXBS];
        bool cnt[MAXN];
        void work(int u,const Block &b2){
            for(int x:has[u]){
                cnt[x]=1;
            }
            For(v,1,b2.B){
                for(int x:b2.has[v]){
                    f[u][v]+=cnt[x];
                }
            }
            for(int v:g[u]){
                work(v,b2);
            }
            for(int x:has[u]){
                cnt[x]=0;
            }
        }
        void add(int u,unsigned long long k,Block &b2){
            int b=bel[u],p=pos[b];
            For(i,1,b2.B){
                b2.sum[i]+=k*f[b][i];
            }
            if(u!=p){
                do{
                    b2.val[u]+=k;
                    b2.sum[b2.in[u]]+=k;
                    u=fa[u];
                }while(u!=p);
            }
            do{
                sum[b]+=k;
                b=bfa[b];
            }while(b);
        }
        unsigned long long query(int u,Block &b1){
            int b=bel[u],p=pos[b];
            unsigned long long ans=0;
            if(u!=p){
                do{
                    ans+=b1.sum[b1.in[u]];
                    ans+=val[u];
                    u=fa[u];
                }while(u!=p);
            }
            do{
                ans+=sum[b];
                b=bfa[b];
            }while(b);
            return ans;
        }
    public:
        void ins(int u,int v){
            e[u].push_back(v);
            e[v].push_back(u);
        }
        void init(int op){
            B=min(MAXB,n);
            dfs(1,0);
            For(i,2,n){
                lg[i]=lg[i>>1]+1;
            }
            For(i,1,lg[n]){
                For(j,1,n-(1<<i)+1){
                    st[i][j]=get(st[i-1][j],st[i-1][j+(1<<(i-1))]);
                }
            }
            For(i,1,B){
                is[i]=1;
            }
            shuffle(is+2,is+n+1,Rand);
            fill(1);
            block(1,0);
            For(i,2,B){
                g[bfa[i]].push_back(i);
            }
            For(i,1,B){
                int u=pos[i];
                do{
                    has[i].push_back(u);
                    in[u]=i;
                    u=fa[u];
                }while(u&&!is[u]);
            }
            if(op==2){
                For(i,1,n){
                    val[i]=a[i];
                }
                For(i,1,B){
                    for(int u:has[i]){
                        sum[i]+=a[u];
                    }
                }
            }
        }
        void calc(const Block &b2){
            work(1,b2);
        }
        void add(int u,int v,unsigned long long k,Block &b2){
            add(u,k,b2);
            add(v,k,b2);
            int l=LCA(u,v);
            add(l,-k,b2);
            if(fa[l]) add(fa[l],-k,b2);
        }
        unsigned long long query(int u,int v,Block &b1){
            unsigned long long ans=0;
            ans+=query(u,b1);
            ans+=query(v,b1);
            int l=LCA(u,v);
            ans-=query(l,b1);
            if(fa[l]) ans-=query(fa[l],b1);
            return ans;
        }
}b1,b2;
void init(){
    b1.init(1);
    b2.init(2);
    b1.calc(b2);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    For(i,1,n){
        cin>>a[i];
    }
    For(i,1,n-1){
        int u,v;
        cin>>u>>v;
        b1.ins(u,v);
    }
    For(i,1,n-1){
        int u,v;
        cin>>u>>v;
        b2.ins(u,v);
    }
    init();
    while(m--){
        int u,v;
        unsigned long long k;
        cin>>u>>v>>k;
        b1.add(u,v,k,b2);
        cout<<b2.query(u,v,b1)<<'\n';
    }
    return 0;
}
```

:::
