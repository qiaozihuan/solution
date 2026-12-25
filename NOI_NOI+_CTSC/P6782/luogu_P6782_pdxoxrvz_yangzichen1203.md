根号分治+莫队。

# 分析

设 $cnt_u$ 表示 $u$ 子树内编号为 $[l,r]$ 区间内的点的个数。可以容斥计算。

$$ans=\binom{cnt_u}{2}-\sum_{v\in son_u}\binom{cnt_v}{2}$$

对于 $\binom{cnt_u}{2}$ 部分，可以用树状数组直接在树上统计。时间复杂度 $O(n\log n)$。

对于 $\sum_{v\in son_u}\binom{cnt_v}{2}$ 部分，考虑对点的度数根号分治。

# Part 1

当 $deg_u\le B$ 时，对于 $u$ 的每一个儿子 $v$ 暴力求 $cnt_v$，发现有 $O(n)$ 次加入操作，$O(mB)$ 次查询操作。用 $O(\sqrt n)-O(1)$ 的分块维护，时间复杂度 $O(n\sqrt n+mB)$。然而空间复杂度是 $O(n+mB)$ 的，考虑把询问 $(l,r,u,id)$ 挂在点 $u$ 上，每次遍历一个儿子时记录一下该儿子的贡献，更新父节点答案，空间复杂度做到 $O(n+m)$。

# Part 2

当 $deg_u>B$ 时，一个简单的想法时对每一个点的儿子染色，然后莫队统计贡献。然而，这样做的时间复杂度是 $O(n\sum\sqrt m)$，当每个点对应了 $O\left(\dfrac{mB}{n}\right)$ 个询问时，时间复杂度退化到 $O\left(n\sqrt{\dfrac{mn}{B}}\right)$，$B=O\left(\dfrac{n}{m^{\frac{1}{3}}}\right)$ 时，可以做到 $O(nm^{\frac{2}{3}})$。

还可以做的更好。对大小前 $D$ 大的儿子采取第一部分的方法，对其他儿子采取莫队的方法。经过精细分析，时间复杂度为 $O\left(mD+n\sqrt{m\log_D n}+m\log m+\dfrac{n^2}{B}\right)$。

# 汇总

总时间复杂度：$O\left(n\sqrt n+mB+mD+n\sqrt{m\log_D n}+m\log m+\dfrac{n^2}{B}\right)$。

当 $B=O\left(\dfrac{n}{\sqrt m}\right),D=O(n^k),k\in\left(0,\dfrac{1}{2}\right)$ 时，时间复杂度取到 $O(n\sqrt n+n\sqrt m+m\log m)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 200005
#define MAXM 450
class Block{
    private:
        int sz,bs,L[MAXM],R[MAXM],id[MAXN];
        int a[MAXN],b[MAXM];
    public:
        void init(int n){
            sz=sqrt(n);bs=(n+sz-1)/sz;
            For(i,1,bs){
                L[i]=R[i-1]+1;
                R[i]=min(n,i*sz);
            }
            For(i,1,bs){
                For(j,L[i],R[i]){
                    id[j]=i;
                }
            }
        }
        void clear(){
            memset(a,0,sizeof(a));
            memset(b,0,sizeof(b));
        }
        void insert(int x){
            For(i,x,R[id[x]]){
                a[i]++;
            }
            For(i,id[x]+1,bs){
                b[i]++;
            }
        }
        inline int query(int x){
            return b[id[x]]+a[x];
        }
        inline int query(int l,int r){
            return query(r)-query(l-1);
        }
}b;
int n,m,rt,l[MAXN],r[MAXN];
vector<int> e[MAXN],q[MAXN];
int sz[MAXN];
void dfs1(int u,int f){
    sz[u]=1;
    for(int v:e[u]){
        if(v==f) continue;
        dfs1(v,u);
        sz[u]+=sz[v];
    }
    if(f) e[u].erase(find(e[u].begin(),e[u].end(),f));
    sort(e[u].begin(),e[u].end(),[&](int x,int y){
        return sz[x]>sz[y];
    });
}
int id[MAXN],tot=0,pos[MAXN];
void dfs2(int u){
    id[u]=++tot;pos[tot]=u;
    for(int v:e[u]){
        dfs2(v);
    }
}
vector<int> at[MAXN];
int lst[MAXN],pre[MAXN],ed[MAXN];
long long ans[MAXN];
int col[MAXN],cnt[MAXN];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m>>rt;
    For(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    For(i,1,m){
        int x;
        cin>>l[i]>>r[i]>>x;
        q[x].push_back(i);
    }
    dfs1(rt,0);
    dfs2(rt);
    int B=sqrt(n)*0.3;
    For(u,1,n){
        at[id[u]-1].push_back(u);
        at[id[u]].push_back(u);
        if(e[u].size()<=B){
            for(int v:e[u]){
                at[id[v]+sz[v]-1].push_back(u);
            }
        }else{
            For(i,0,B-1){
                at[id[e[u][i]]+sz[e[u][i]]-1].push_back(u);
            }
            at[id[u]+sz[u]-1].push_back(u);
        }
    }
    b.init(n);
    For(i,1,n){
        b.insert(pos[i]);
        for(int u:at[i]){
            for(int x:q[u]){
                int c=b.query(l[x],r[x])-lst[x];
                if(i>=id[u]){
                    ans[x]+=1ll*pre[x]*c;
                    pre[x]+=c;
                }
                lst[x]+=c;ed[x]=c;
            }
        }
    }
    For(u,1,n){
        if(e[u].size()<=B+1) continue;
        for(int x:q[u]){
            ans[x]+=1ll*ed[x]*(ed[x]-1)/2;
        }
        memset(col,-1,sizeof(col));
        For(i,B,e[u].size()-1){
            int v=e[u][i];
            For(j,id[v],id[v]+sz[v]-1){
                col[pos[j]]=i-B;
            }
        }
        vector<int> a;
        For(i,1,n){
            if(col[i]!=-1){
                a.push_back(i);
            }
        }
        vector<int> op;
        for(int x:q[u]){
            l[x]=lower_bound(a.begin(),a.end(),l[x])-a.begin();
            r[x]=upper_bound(a.begin(),a.end(),r[x])-a.begin()-1;
            if(l[x]<=r[x]){
                op.push_back(x);
            }
        }
        int sz=a.size()/sqrt(op.size()+1)+1;
        sort(op.begin(),op.end(),[&](int x,int y){
            if(l[x]/sz!=l[y]/sz) return l[x]<l[y];
            else return (l[x]/sz)&1?r[x]>r[y]:r[x]<r[y];
        });
        long long now=0;
        memset(cnt,0,sizeof(cnt));
        auto add=[&](int x){
            now+=cnt[col[x]]++;
        };
        auto del=[&](int x){
            now-=--cnt[col[x]];
        };
        int L=0,R=-1;
        for(int x:op){
            while(L>l[x]){
                add(a[--L]);
            }
            while(R<r[x]){
                add(a[++R]);
            }
            while(L<l[x]){
                del(a[L++]);
            }
            while(R>r[x]){
                del(a[R--]);
            }
            ans[x]-=now;
        }
    }
    For(i,1,m){
        cout<<ans[i]<<'\n';
    }
    return 0;
}
```
:::
