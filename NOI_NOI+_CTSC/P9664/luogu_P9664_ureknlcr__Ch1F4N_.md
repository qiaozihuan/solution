介绍两种做法。

下文 $n = \sum |S_i|$。

## 基于广义后缀自动机的做法

将所有串插入广义后缀自动机，合并两个串的代价是两个串各选一个点（前缀），其 LCA 代表的节点的长度最大值，考虑去模拟 Kruskal 的过程，我们按照长度从大往小枚举节点，将这个节点自身挂着的颜色和儿子子树内挂着的颜色合并，看似不好维护，实则我们发现儿子一定比父亲先处理，因此实际上儿子子树内只会有一种颜色，暴力合并，并查集维护即可做到 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e6+114;
struct SAM{
    int fa,len;
    int son[26];
}nd[maxn<<1];
int rt,lst,tot;
vector<int> col[maxn<<1];
vector<int> E[maxn<<1];
int fa[maxn];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
void ins(char c,int id){
    if(nd[lst].son[c-'a']==0){
        int u=++tot,v=lst;
        col[u].push_back(id);
        lst=u;
        nd[u].len=nd[v].len+1;
        while(v!=0&&nd[v].son[c-'a']==0) nd[v].son[c-'a']=u,v=nd[v].fa;
        if(v==0){
            nd[u].fa=rt;
        }else{
            int q=nd[v].son[c-'a'];
            if(nd[q].len==nd[v].len+1){
                nd[u].fa=q;
            }else{
                int nq=++tot;
                nd[nq]=nd[q];
                nd[nq].len=nd[v].len+1;
                while(v!=0&&nd[v].son[c-'a']==q) nd[v].son[c-'a']=nq,v=nd[v].fa;
                nd[u].fa=nd[q].fa=nq;
            }
        }
    }else{
        int v=lst,q=nd[v].son[c-'a'];
        if(nd[q].len==nd[v].len+1){
            col[q].push_back(id);
            lst=q;
        }else{
            int nq=++tot;
            lst=nq;
            nd[nq]=nd[q];
            col[nq].push_back(id);
            nd[nq].len=nd[v].len+1;
            while(v!=0&&nd[v].son[c-'a']==q) nd[v].son[c-'a']=nq,v=nd[v].fa;
            nd[q].fa=nq;
        }
    }   
}
int p[maxn<<1];
void dfs(int u){
    p[u]=u;
    for(int v:E[u]) dfs(v);
}
bool cmp(int x,int y){
    return nd[x].len>nd[y].len;
}
int C[maxn<<1];
long long ans;
void solve(){
    sort(p+1,p+tot+1,cmp);
    for(int i=1;i<=tot;i++){
        int u=p[i];
        if(col[u].size()>0) C[u]=found(col[u][0]);
        for(int j=1;j<col[u].size();j++){
            int v=col[u][j];
            v=found(v);
            if(C[u]==0){
                C[u]=v;
            }
            if(v!=C[u]){
                ans+=nd[u].len;
                fa[v]=C[u];
            }
        }
        for(int v:E[u]){
            C[v]=found(C[v]);
            if(C[v]==0) continue;
            if(C[u]==0) C[u]=C[v];
            if(C[v]!=C[u]){
                ans+=nd[u].len;
                fa[C[v]]=C[u];
            }
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    rt=++tot;
    lst=rt;
    for(int i=1;i<=t;i++){
        lst=rt;
        fa[i]=i;
        string S;
        cin>>S;
        for(char x:S) ins(x,i);
    }
    for(int i=2;i<=tot;i++) E[nd[i].fa].push_back(i);
    dfs(rt);
    solve();
    cout<<ans<<'\n';
    return 0;
}
```

## 基于后缀数组的做法

考虑将每个串后面加个分割字符然后拼起来，合并两个串的代价是两个串各选一个后缀，其 LCP 的最小值，还是考虑去模拟 Kruskal 的过程，当我们加入后缀 $i,j$ 构成的边时，其权值是 $\min_{k=rk_i+1}^{rk_j} h_k$，由于是从大往小枚举，而你将区间范围减少后 $\min$ 一定不减，所以其实可以认为 $rk_i,rk_j$ 之间所有的区间代表的边都在加入 $i,j$ 前被加入，也就是这条边无用，除非 $rk_j = rk_i+1$，也就是我们只需要对这 $O(n)$ 条边跑一遍 Kruskal 即可，时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 4e6+214;
int n;
int T;
int S[maxn];
int x[maxn],y[maxn],sa[maxn],t[maxn];
int h[maxn];
int id[maxn];
int m;
int fa[maxn];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
int s[maxn];
void resort(){
    for(int i=1;i<=m;i++) t[i]=0;
    for(int i=1;i<=n;i++) t[x[i]]++;
    for(int i=1;i<=m;i++) t[i]+=t[i-1];
    for(int i=n;i>=1;i--) sa[t[x[y[i]]]--]=y[i];
}
bool cmp(int x,int y){
    return h[x]>h[y];
}
long long ans;
void build(){
    for(int i=1;i<=n;i++){
        x[i]=S[i],y[i]=i;
    }
    resort();
    for(int k=1;k<=n;k<<=1){
        int p=0;
        for(int i=n-k+1;i<=n;i++) y[++p]=i;
        for(int i=1;i<=n;i++){
            if(sa[i]>k) y[++p]=sa[i]-k;
        }
        resort();
        swap(x,y);
        x[sa[1]]=p=1;
        for(int i=2;i<=n;i++){
            x[sa[i]]=(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])?p:++p;
        }
        m=p;
    }
    int k=0;
    for(int i=1;i<=n;i++){
        if(k>0) k--;
        while(S[i+k]==S[sa[x[i]-1]+k]) k++;
        h[x[i]]=k;
    }
    for(int i=1;i<=n;i++) s[i]=i;
    sort(s+1,s+n+1,cmp);
    for(int i=1;i<=n;i++){
        int p=s[i];
        if(p!=1){
            int u=found(id[sa[p-1]]),v=found(id[sa[p]]);
            if(u!=v){
                fa[u]=v;
                ans+=h[p];
            }   
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;
    m=maxn-1;
    for(int i=1;i<=T;i++){
        fa[i]=i;
        string s;
        cin>>s;
        for(char x:s) S[++n]=x,id[n]=i;
        S[++n]='z'+i,id[n]=i;
    }
    build();
    cout<<ans<<'\n';
    return 0;
}
```
