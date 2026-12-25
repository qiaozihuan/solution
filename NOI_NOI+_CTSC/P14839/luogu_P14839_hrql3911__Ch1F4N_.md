**首先考虑精细点刻画解的结构**，考虑对结构分类一下，把解中同时出现在 $A,B$ 中的数取出来记作 $S$，那么相当于 $0,L \in S$ 然后 $S$ 中相邻的数有转移代价。

考虑 $S$ 中相邻的元素 $x,y$，那么想要合法就必须往 $x,y$ 之间添加一串 $A$ 中元素和 $B$ 中元素，下面只对 $A$ 中元素分析，$B$ 中元素带来的代价是类似的：$p_1=x<p_2<p_3<\dots<p_k=y$ 要求任意 $1 \leq i < k$ 都有 $p_{i+1}-p_i \leq a$。

考虑怎么对于 $x,y$ 刻画 $\min k$，容易发现对于每个 $A$ 中元素 $i$ 记 $R_i$ 表示 $A_j-A_i \leq a$ 的 $\max j$，那么从 $x$ 开始不断沿着 $R$ 向后跳即可。

考虑怎么对于 $x,y$ **快速地**刻画 $\min k$，看似不太好办？**考虑先比较粗略地刻画**，具体而言如果让每个 $i$ 向 $R_i$ 连边得到一棵树，那我们发现 $dep_x-dep_y$ 可以大致地刻画出 $\min k$。

手玩一下可以发现唯一的缺陷在于我们令 $x$ 不断跳父亲直到跳到深度为 $dep_y$ 时的祖先为 $z$，若 $z<y$ 则会使得代价多 $1$。

考虑更好的刻画这件事，对于得到的树先走更小的儿子得到一组 dfs 序，那么 $x$ 的 dfs 序小于 $y$ 的 dfs 序则会使得代价多 $1$。

于是转移形如 $dp_i=(\min_{j<i} dp_j+v_j+[f_j<f_i]+[g_j<g_i])-v_i$。

考虑用 cdq 分治处理 $[f_j<f_i]$ 的代价，至于 $[g_j<g_i]$ 的代价则考虑从**值**上分析，具体而言 $[g_j<g_i]$ 最多造成 $1$ 的代价，所以设 $dp_j+v_j$ 最小值为 $mi$，只需要对于 $dp_j+v_j$ 取到 $mi$ 和 $mi+1$ 的 $j$ 记录最小的 $g_j$ 即可，总时间复杂度 $O(n \log n)$，注意常数特别是不要离散化写的常数太大了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 2e6+114;
int n,m,L,a,b;
int A[maxn],B[maxn];
int p[maxn],q;
int jumpA[maxn],jumpB[maxn];
int depA[maxn],depB[maxn];
vector<int> EA[maxn],EB[maxn];
int dfnA[maxn],dfnB[maxn];
int dfncntA,dfncntB;
void dfsA(int u){
    dfnA[u]=++dfncntA;
    reverse(EA[u].begin(),EA[u].end());
    for(int v:EA[u]) dfsA(v);
}
void dfsB(int u){
    dfnB[u]=++dfncntB;
    reverse(EB[u].begin(),EB[u].end());
    for(int v:EB[u]) dfsB(v);
}
int dp[maxn];
const int inf = 1e18+114;
int idA[maxn],idB[maxn];
bool cmp(int x,int y){
    return dfnA[idA[x]]>dfnA[idA[y]];
}
int trans[maxn<<1];
void solve(int l,int r,vector<int> S){
    if(l==r){
        return ;
    }
    int mid=(l+r)>>1;
    vector<int> ls,rs;
    for(int x:S){
        if(x<=mid) ls.push_back(x);
        else rs.push_back(x);
    }
    solve(l,mid,ls);
    int mi=inf;
    for(int x:S){
        if(x<=mid){
            mi=min(mi,dp[x]+depA[idA[x]]+depB[idB[x]]);
            trans[dp[x]+depA[idA[x]]+depB[idB[x]]]=max(trans[dp[x]+depA[idA[x]]+depB[idB[x]]],dfnB[idB[x]]);
        }else{
            if(mi<inf){
                for(int i=0;i<=1;i++){
                    if(trans[mi+i]>0){
                        dp[x]=min(dp[x],mi+i+(trans[mi+i]<dfnB[idB[x]])-1-depA[idA[x]]-depB[idB[x]]);
                    }
                }
            }
        }
    }
    for(int x:ls){
        trans[dp[x]+depA[idA[x]]+depB[idB[x]]]=0;
    }
    mi=inf;
    for(int x:ls){
        mi=min(mi,dp[x]+depA[idA[x]]+depB[idB[x]]);
        trans[dp[x]+depA[idA[x]]+depB[idB[x]]]=max(trans[dp[x]+depA[idA[x]]+depB[idB[x]]],dfnB[idB[x]]);
    }
    for(int x:rs){
        if(mi<inf){
            for(int i=0;i<=1;i++){
                if(trans[mi+i]>0){
                    dp[x]=min(dp[x],mi+i+(trans[mi+i]<dfnB[idB[x]])-depA[idA[x]]-depB[idB[x]]);
                }
            }
        }
    }
    for(int x:ls){
        trans[dp[x]+depA[idA[x]]+depB[idB[x]]]=0;
    }
    solve(mid+1,r,rs);
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>L>>a>>b;
    for(int i=1;i<=n;i++) cin>>A[i];
    for(int i=1;i<=m;i++) cin>>B[i];
    for(int i=1;i<n;i++){
        if(A[i+1]-A[i]>a){
            cout<<"-1\n";
            return 0;
        }
    }
    for(int i=1;i<m;i++){
        if(B[i+1]-B[i]>b){
            cout<<"-1\n";
            return 0;
        }
    }
    for(int i=1;i<=n;i++){
        int j=lower_bound(B+1,B+m+1,A[i])-B;
        if(B[j]==A[i]){
            p[++q]=A[i];
            idA[q]=i;
            idB[q]=j;
        }
    }
    jumpA[n]=n+1;
    int to=n;
    for(int i=n-1;i>=1;i--){
        while(A[to]-A[i]>a) to--;
        jumpA[i]=to;
    }
    to=m;
    jumpB[m]=m+1;
    for(int i=m-1;i>=1;i--){
        while(B[to]-B[i]>b) to--;
        jumpB[i]=to;
    }
    depA[n]=1;
    for(int i=n-1;i>=1;i--){
        depA[i]=depA[jumpA[i]]+1;
        EA[jumpA[i]].push_back(i);
    }
    depB[m]=1;
    for(int i=m-1;i>=1;i--){
        depB[i]=depB[jumpB[i]]+1;
        EB[jumpB[i]].push_back(i);
    }
    dfsA(n);
    dfsB(m);
    for(int i=1;i<=q;i++) dp[i]=inf;
    dp[1]=1;
    vector<int> S;
    for(int i=1;i<=q;i++) S.push_back(i);
    sort(S.begin(),S.end(),cmp);
    solve(1,q,S);
    cout<<dp[q]<<"\n";
    return 0;
}
```
