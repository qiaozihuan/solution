不错的重构树练习题。

我们考虑一个问题，就是这个题怎么做能做到最大。

我们考虑对于这个求值去看概念。我们发现，这等价于对于所有点对 $(u,v)$ 均会在断开 $(u,v)$ 的边产生贡献。那么我们就可以考虑取到上界，即 $u$ 到 $v$ 的路径 $\max$。我们只需要从大往小断开即可。然后我们对于从小往大加边这一过程的树建立新点。每个边代表一次合并。这样我们通过重构树就得到了一颗新的树。我们发现我们可以通过 $dfn$ 进行连续的修改。

题目转化成了一个区间加单点查。树状数组板子。
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=3e5+5;
struct node{
    int u,v,bh;
    long long s;
}edge[N];
bool cmp(node x,node y){
    return x.s==y.s?x.bh<y.bh:x.s>y.s;
}
int lowbit(int x){
    return x&-x;
}
long long s[N];
int n;
int f[N],l[N],r[N];
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
void upd(int w,long long x){for(int i=w;i<=n;i+=lowbit(i))s[i]+=x;}
long long query(int w){long long ans=0;for(int i=w;i;i-=lowbit(i))ans+=s[i];return ans;}
int dfn[N],cnt;
vector<int>a[N];
void merge(int u,int v){
    int x=find(u),y=find(v);
    f[y]=x;
}
int ld[N],rd[N],siz[N];
void dfs(int w){
    if (w<=n) dfn[w]=++cnt,ld[w]=rd[w]=dfn[w],siz[w]=1;
    else{ for(int i=0;i<a[w].size();i++) dfs(a[w][i]),siz[w]+=siz[a[w][i]];ld[w]=ld[l[w]],rd[w]=rd[r[w]];}
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<n;i++) cin>>edge[i].u>>edge[i].v>>edge[i].s,edge[i].bh=i;
    sort(edge+1,edge+n,cmp);
    for(int i=1;i<=n*2-1;i++) f[i]=i;
    for(int i=n-1;i>=1;i--){
        int g=n+i;
        l[g]=find(edge[i].u);
        r[g]=find(edge[i].v);
        f[l[g]]=g;
        f[r[g]]=g;
        a[g].push_back(l[g]);
        a[g].push_back(r[g]);
    }
    dfs(n+1);
//    for(int i=n+1;i<2*n;i++) cout<<ld[i]<<" "<<rd[i]<<endl;
    long long sum=0,x=0,ans=0;
    for(int i=1;i<n;i++){
        int p=n+i;
        int lpl=ld[p];
        int lpr=ld[p]+siz[l[p]]-1;
        int rpr=rd[p];
        int rpl=rd[p]-siz[r[p]]+1;
        upd(lpl,siz[r[p]]*1ll*edge[i].s);
        upd(lpr+1,-siz[r[p]]*1ll*edge[i].s);
        upd(rpl,siz[l[p]]*1ll*edge[i].s);
        upd(rpr+1,-siz[l[p]]*1ll*edge[i].s);
        sum+=(2*siz[r[p]]*1ll*siz[l[p]]*edge[i].s);
        long long x1,x2;
        cin>>x1>>x2;
        x1=x1^x,x2=x2^x;
        long long xp=query(dfn[x1]);
        upd(dfn[x1],x2-xp);
        upd(dfn[x1]+1,xp-x2);
        sum=sum+x2-xp;
        ans^=(x=sum);   
	}
    cout<<ans<<endl;
    return 0;
}
```
