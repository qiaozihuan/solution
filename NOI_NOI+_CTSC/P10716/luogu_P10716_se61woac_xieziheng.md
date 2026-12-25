我好像做的有点麻烦。

首先注意到 $A$ 是 $S[1,i]$ 的 $\text{border}$，那么考虑先建出失配树。

然后发现若 $A$ 满足条件，则 $A$ 的 $\text{border}$ 也满足条件。那么所有的 $A$ 对应失配树上从根到 $i$ 的链的前一部分，二分或者倍增就转成判定可行性问题。

考虑建出后缀数组，然后从大到小扫 $A$ 的长度 $l$，维护出所有和 $S$ 的最长公共前缀长度 $\geq l$ 的位置对应后缀数组上的区间。

那么通过枚举 $A$ 出现的次数，每次找到下一个不和这个重叠以 $A$ 为前缀的后缀，然后记录位置。那么对于位置 $A=S[1,x]$ 和询问 $i,k$，合法当且仅当 $p_{x,k}\leq i$，$p_{x,k}$ 表示 $A$ 在前缀不重叠的出现 $k$ 次最后那个位置的最小下标。

然后考虑如何维护，发现就是两个操作：

- 向集合中加入一个元素 $u$。

- 查询集合中第一个大于等于 $v$ 的元素 $x$ 的值。

可以树状数组倍增。

这样就做完了，复杂度 $\mathcal{O}(n\log^2 n +q \log n)$。

```cpp
#include <bits/stdc++.h>
#define il inline
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
typedef unsigned long long ll;
const int N=2e5+5;const ll mul=131;
int n,m,ans[N];char s[N];int sa[N],rk[N],height[N];ll h[N],pw[N];pii a[N];
il ll get(int l,int r){return h[r]-h[l-1]*pw[r-l+1];}
il bool cmp(int x,int y){
    int l=0,r=min(n-x+1,n-y+1),mid,ret=0;
    while(l<=r){
        mid=(l+r)>>1;
        if(get(x,x+mid-1)==get(y,y+mid-1)) ret=mid,l=mid+1;
        else r=mid-1;
    }
    return s[x+ret]<s[y+ret];
}
int t[N];
il void add(int x,int v){while(x<=n) t[x]+=v,x+=(x&-x);}
il int get(int x){int ret=0;while(x) ret+=t[x],x-=(x&-x);return ret;}
il int jump(int v){
    int x=0;
    for(int i=18;i>=0;--i) if(x+(1<<i)<=n && t[x+(1<<i)]<=v) x+=(1<<i),v-=t[x];
    return x+1;
}
vector<pii> e[N];
vector<int> g[N];
vector<int> f[N];
int de[N],nxt[N],fa[N][20];
void dfs(int x){
    if(x) fa[x][0]=nxt[x];else fa[x][0]=-1;
    for(int i=1;i<=18;++i) fa[x][i]=fa[fa[x][i-1]][i-1];
    for(int y:g[x]) de[y]=de[x]+1,dfs(y);
}
int mi[N],p;
il int ck(int x,int r,int k){
    return !x || (f[x].size()>k && f[x][k] && f[x][k]<=r);
}
int x,y,z,u,v,w,l,r,mid,ret;
int main(){
    scanf("%d%s",&n,s+1);
    for(int i=2,j=0;i<=n;++i){
        while(j && s[i]!=s[j+1]) j=nxt[j];
        if(s[i]==s[j+1]) ++j;
        nxt[i]=j,g[nxt[i]].push_back(i);
    }g[0].push_back(1);
    dfs(0);
    scanf("%d",&m);
    for(int i=1;i<=m;++i) scanf("%d%d",&a[i].fi,&a[i].se),e[a[i].se].push_back({a[i].fi,i});
    pw[0]=1ull;
    for(int i=1;i<=n;++i) pw[i]=pw[i-1]*mul,h[i]=h[i-1]*mul+s[i],sa[i]=i;
    stable_sort(sa+1,sa+1+n,cmp);
    for(int i=1;i<=n;++i) rk[sa[i]]=i;
    for(int i=1,k=0;i<=n;++i){
        if(!rk[i]) continue;
        if(k) --k;
        while(s[i+k]==s[sa[rk[i]-1]+k]) ++k;
        height[rk[i]-1]=k;
    }
    p=rk[1],mi[p-1]=height[p-1],mi[p+1]=height[p],mi[p]=n;
    for(int i=p-2;i>=1;--i) mi[i]=min(mi[i+1],height[i]);
    for(int i=p+2;i<=n;++i) mi[i]=min(mi[i-1],height[i-1]);
    l=r=p,add(1,1);
    for(int i=n;i;--i){
        while(l>1 && mi[l-1]>=i) add(sa[--l],1);
        while(r<n && mi[r+1]>=i) add(sa[++r],1);
        x=i;
        f[i].resize(n/i+1);
        for(int j=2;i*j<=n;++j){
            y=jump(get(x)),x=y+i-1;
            if(x>n) break;
            f[i][j]=x;
        }
    }
    for(int i=1;i<=m;++i){
        if(a[i].se==1) ans[i]=1;
        else{
            l=0,r=de[a[i].fi]-1,ret=0,x=a[i].fi;
            for(int j=18;j>=0;--j)
                if(fa[x][j]!=-1 && de[x]>=(1<<j) && !ck(fa[x][j],a[i].fi,a[i].se)) x=fa[x][j];
            ans[i]=de[x]-1;
        }
        printf("%d\n",ans[i]);
    }
    return 0;
}
```
