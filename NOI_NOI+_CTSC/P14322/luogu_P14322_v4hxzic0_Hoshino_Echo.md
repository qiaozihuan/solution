这个题卡空间是何意味。

我们考虑这个题。我们考虑首先对于每个点理出来一个支配区间 $[L_i,R_i]$ 这个单调栈是简单的。然后我们考虑对一组 $(l,r)$ 的询问区间，显然只有 $L_i \le l \le i \le r$ 的 $a_i$ 可能作为最大值贡献。然后我们考虑对 $R$ 的位置进行分类讨论。首先对于 $L_i \le l \le i \le r \le R_i$ 的 $i$ 显然只会有一对，就是 $[l,r]$ 的最大值。我们把这一对的贡献提前算好。然后剩下的 $L_i \le l \le i \le R_i < r$ 的贡献，我们发现贡献是一定的。但是这样的式子直接算有一定的困难，我们差分一下分成 $[L_i,R_i]$ 和 $[i+1,R_i]$ 两段即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=1e6+5,V=1e6;
vector<int>c[N];
bool vis[N];
int a[N],cnt[N],b[N],L[N],R[N];
int st[N][20];
void init(){
    for(int i=2;i<=V;i++){
        if (vis[i]) continue;
        for(int j=i;j<=V;j+=i){
            c[j].push_back(i);
            vis[j]=1;
        }
    }
}
void dfs(int x,int now,int p){
    if (p==c[x].size()){cnt[now]++;return;}
    dfs(x,now,p+1);
    while(now%c[x][p]==0) now/=c[x][p],dfs(x,now,p+1);
}
struct BIT{
    int s[N],n;
    void init(){for(int i=1;i<=n;i++) s[i]=0;}
    int lowbit(int x){return x&-x;}
    void add(int w,int x){for(int i=w;i<=n;i+=lowbit(i)) s[i]+=x;}
    int query(int w){
        int sum=0;
        for(int i=w;i;i-=lowbit(i)) sum+=s[i];
        return sum;
    }
}bit;
int sta[N],top,ls[N],rs[N],ans[N],g[N],sum[N];
vector<pair<pair<int,int>,int> >d[N];
vector<pair<int,int> >e[N];
int qmx(int l,int r){
    int k=log2(r-l+1);
    if (a[st[l][k]]>=a[st[r-(1<<k)+1][k]]) return st[l][k];
    else return st[r-(1<<k)+1][k]; 
}
vector<int>f[N],op[N];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    init();
    int n,m,x;
    cin>>n>>m>>x;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) cin>>b[i];
    for(int i=1;i<=n;i++) b[i]=abs(b[i]-x);
    for(int i=1;i<=n;i++) sum[i]=sum[i-1]+(b[i]==0);
    for(int i=1;i<=m;i++) cin>>L[i];
    for(int i=1;i<=m;i++) cin>>R[i];
    for(int i=1;i<=n;i++){
        while(top&&a[i]>a[sta[top]]) top--;
        ls[i]=sta[top]+1;
        sta[++top]=i;
    }
    top=0;
    sta[++top]=n+1;a[n+1]=1e9+6;
    for(int i=n;i>=1;i--){
        while(top&&a[i]>=a[sta[top]]) top--;
        rs[i]=sta[top]-1;
        sta[++top]=i;
    }
    for(int i=1;i<=n;i++) st[i][0]=i;
    for(int j=1;(1<<j)<=n;j++){
        for(int i=1;i+(1<<j)-1<=n;i++){
            if (a[st[i][j-1]]>=a[st[i+(1<<(j-1))][j-1]]) st[i][j]=st[i][j-1];
            else st[i][j]=st[i+(1<<(j-1))][j-1];
        }
    }
    for(int i=1;i<=m;i++){
        int x=qmx(L[i],R[i]);
        d[x-1].push_back({{i,x},-1});
        d[R[i]].push_back({{i,x},1});
    }
    for(int i=1;i<=n;i++){
        e[i-1].push_back({i,-1});
        e[rs[i]].push_back({i,1});
    }
    for(int i=1;i<=n;i++){
        if (b[i])dfs(b[i],b[i],0);
        for(int j=0;j<d[i].size();j++) ans[d[i][j].first.first]+=cnt[a[d[i][j].first.second]]*d[i][j].second;
        for(int j=0;j<e[i].size();j++) g[e[i][j].first]+=cnt[a[e[i][j].first]]*e[i][j].second;
    }
    for(int i=1;i<=n;i++) d[i].clear(),e[i].clear();
    bit.n=n;bit.init();
    for(int i=1;i<=n;i++) f[rs[i]].push_back(i);
    for(int i=1;i<=m;i++) op[R[i]].push_back(i);
    for(int i=1;i<=n;i++){
        for(int j=0;j<op[i].size();j++) ans[op[i][j]]+=bit.query(L[op[i][j]]);
        for(int j=0;j<f[i].size();j++) bit.add(ls[f[i][j]],g[f[i][j]]),bit.add(f[i][j]+1,-g[f[i][j]]);
    }
    for(int i=1;i<=m;i++) cout<<ans[i]+sum[R[i]]-sum[L[i]-1]<<" ";
    return 0;
}
```
