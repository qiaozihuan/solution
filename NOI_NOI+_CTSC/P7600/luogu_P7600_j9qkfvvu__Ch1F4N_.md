貌似时间复杂度比较劣，但是非常好想。

注意到度数小于等于 $k$ 的限制对于本来度数小于等于 $k$ 的点是完全无意义的。

所以直接枚举 $k$，将度数大于 $k$ 的点取出来建虚树，在虚树上 dp，具体而言考虑设计 $dp_{u,0/1}$ 表示考虑 $u$ 的子树并且点 $u$ 保留了不超过 $k-1$ 或者 $k$ 条边，其余子树内的点均保留了不超过 $k$ 条边的最小代价，转移形如将一条边的割去代价更改后求出一个点所有儿子边割去代价的前 $k$ 大或者前 $k-1$ 大和，对顶堆维护即可，由于度数之和是 $O(n)$ 的，时间复杂度是 $O(\sum_{i=1}^n \frac{n}{i} \log n) = O(n \log^2 n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
vector<int> E[maxn];
int fa[maxn];
int dep[maxn];
int top[maxn],sz[maxn],son[maxn];
int dfn[maxn],dfncnt;
void dfs(int u){
    dfn[u]=++dfncnt;
    sz[u]=1;
    dep[u]=dep[fa[u]]+1;
    for(int v:E[u]){
        if(v!=fa[u]){
            fa[v]=u;
            dfs(v);
            sz[u]+=sz[v];
            if(sz[v]>sz[son[u]]) son[u]=v;
        }
    }
}
void init(int u,int tp){
    top[u]=tp;
    if(son[u]!=0) init(son[u],tp);
    for(int v:E[u]){
        if(v!=fa[u]&&v!=son[u]) init(v,v);
    }
}
int LCA(int u,int v){
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        u=fa[top[u]];
    }
    if(dep[u]<dep[v]) swap(u,v);
    return v;
}
long long val[maxn];
struct node{
    multiset<long long> S1,S2;
    long long sum;
}ds[maxn];
int k;
void del(int u){
    int x=fa[u];
    if(ds[x].S1.find(val[u])!=ds[x].S1.end()){
        ds[x].S1.erase(ds[x].S1.find(val[u]));
        if(ds[x].S1.size()<k&&ds[x].S2.size()>0){
            long long del=(*ds[x].S2.rbegin());
            ds[x].sum-=del;
            ds[x].S1.insert(del);
            ds[x].S2.erase(ds[x].S2.find(del));
        }
    }else{
        ds[x].S2.erase(ds[x].S2.find(val[u]));
        ds[x].sum-=val[u];
    }
}
void ins(int u){
    int x=fa[u];
    if(ds[x].S1.size()<k){
        ds[x].S1.insert(val[u]);
    }else{
        if(val[u]>(*ds[x].S1.begin())){
            long long del=(*ds[x].S1.begin());
            ds[x].sum+=del;
            ds[x].S2.insert(del);
            ds[x].S1.erase(ds[x].S1.find(del));
            ds[x].S1.insert(val[u]);
        }else{
            ds[x].sum+=val[u];
            ds[x].S2.insert(val[u]);
        }
    }
}
long long ask(int u,int K){
    if(k==K) return ds[u].sum;
    else if(K==k-1){
        return ds[u].sum+(ds[u].S1.size()==k)*(*ds[u].S1.begin());
    }
}
long long dp[maxn][2];//0 子树内保留了 k-1 条边 1 子树内保留了 k 条边
int cst[maxn];
vector<int> vec[maxn];
vector<int> vE[maxn];
void DP(int u){
    dp[u][0]=dp[u][1]=0;
    long long bas=0;
    for(int v:vE[u]){
        DP(v);
        if(fa[v]==u){
            //v 的代价：割去代价为 dp[v][1]+cst[v] 不割去代价为 dp[v][0];
            //默认为不割去
            //特判割去更优的情况
            if(dp[v][1]+cst[v]<=dp[v][0]){
                bas+=dp[v][1]+cst[v];
                del(v);
                val[v]=0;
                ins(v);
            }else{
                bas+=dp[v][0];
                del(v);
                val[v]=dp[v][1]+cst[v]-dp[v][0];
                ins(v);
            }
        }else{
            bas+=min(dp[v][1]+cst[v],dp[v][0]);
        }
    }
    dp[u][0]=ask(u,k-1),dp[u][1]=ask(u,k);
    dp[u][0]+=bas,dp[u][1]+=bas;
    for(int v:vE[u]){
        if(fa[v]==u){
            del(v);
            val[v]=cst[v];
            ins(v);
        }
    }
}
vector<long long> minimum_closure_costs(int N, vector<int> U, vector<int> V, vector<int> W){
    for(int i=0;i<N-1;i++){
        E[U[i]+1].push_back(V[i]+1);
        E[V[i]+1].push_back(U[i]+1);
    }
    dfs(1);
    init(1,1);
    for(int i=0;i<N-1;i++){
        if(fa[U[i]+1]==V[i]+1) cst[U[i]+1]=W[i];
        else cst[V[i]+1]=W[i];
    }
    for(int i=1;i<=N;i++) vec[E[i].size()].push_back(i);
    vector< pair<int,int> > S;
    k=N;
    vector<long long> ans;
    ans.resize(N);
    for(int i=2;i<=N;i++){
        val[i]=cst[i];
        ins(i);
    }
    for(int i=N-1;i>=1;i--){
        for(int x:vec[i+1]){
            S.push_back(make_pair(dfn[x],x));
        }
        if(S.size()!=0){
            k=i;
            set<int> T;
            T.insert(1);
            sort(S.begin(),S.end());
            for(int i=0;i+1<S.size();i++) T.insert(LCA(S[i].second,S[i+1].second));
            for(pair<int,int> now:S) T.insert(now.second);
            vector< pair<int,int> > build;
            for(int x:T) build.push_back(make_pair(dfn[x],x));
            sort(build.begin(),build.end());
            for(int i=0;i+1<build.size();i++){
                int u=build[i].second,v=build[i+1].second;
                vE[LCA(u,v)].push_back(v);
            }
            for(pair<int,int> now:build){
                int x=now.second;
                while(ds[x].S1.size()>k){
                    long long del=(*ds[x].S1.begin());
                    ds[x].sum+=del;
                    ds[x].S2.insert(del);
                    ds[x].S1.erase(ds[x].S1.find(del));
                }
            }
            DP(1);
            for(pair<int,int> x:build) vE[x.second].clear();
            ans[i]=dp[1][1];
        }
    }
    for(int i=0;i<N-1;i++) ans[0]+=W[i];
    return ans;
}
```
