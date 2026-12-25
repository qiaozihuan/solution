兔兔可爱，但是这题是真无聊。

### 思路

设 $w=\operatorname{lca}(u,v)$，考虑二分，设二分到的点为 $p$，现在我们需要求解 $[l,r]$ 中相对位置小于等于当前位置的点的个数。

若 $p$ 在 $u$ 到 $w$ 上，则相对位置小于等于当前位置的点都在 $p$ 的子树内，求解子树内有多少个在 $[l,r]$ 内的点可以使用线段树合并解决。

若 $p$ 在 $w$ 到 $v$ 上，设 $p$ 往 $v$ 方向的儿子为 $q$，则相对位置小于等于当前位置的点都在 $q$ 的子树外，同上使用线段树合并即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,dep[200010],rt[200010],cnt,f[200010][21];vector<int>e[200010];struct seg{int ls,rs,sum;}t[20000010];
void modify(int &now,int l,int r,int x,int v){
    int tmp=now;t[now=++cnt]=t[tmp];t[now].sum+=v;if(l==r) return ;
    int mid=(l+r)>>1;if(x<=mid) modify(t[now].ls,l,mid,x,v);else modify(t[now].rs,mid+1,r,x,v);
}
void merge(int &a,int b,int l,int r){
    if(!a||!b){a+=b;return ;}if(l==r){t[a].sum+=t[b].sum;return ;}
    int mid=(l+r)>>1,tmp=a;t[a=++cnt]=t[tmp];merge(t[a].ls,t[b].ls,l,mid);merge(t[a].rs,t[b].rs,mid+1,r);t[a].sum=t[t[a].ls].sum+t[t[a].rs].sum;
}
int query(int now,int l,int r,int L,int R){
    if(!now) return 0;if(L<=l&&r<=R) return t[now].sum;
    int mid=(l+r)>>1,res=0;if(L<=mid) res+=query(t[now].ls,l,mid,L,R);if(mid<R) res+=query(t[now].rs,mid+1,r,L,R);return res;
}
signed main(){
    n=read();m=read();for(int i=1;i<n;i++){int u=read(),v=read();e[u].push_back(v);e[v].push_back(u);}
    function<void(int,int)>dfs=[&](int u,int fa){
        dep[u]=dep[fa]+1;f[u][0]=fa;for(int i=1;i<=20;i++) f[u][i]=f[f[u][i-1]][i-1];modify(rt[u],1,n,u,1);
        for(auto v:e[u]) if(v^fa) dfs(v,u),merge(rt[u],rt[v],1,n);
    };dfs(1,0);
    auto lca=[&](int u,int v){
        if(dep[u]<dep[v]) swap(u,v);for(int i=20;~i;i--) if(dep[u]-(1<<i)>=dep[v]) u=f[u][i];if(u==v) return u;
        for(int i=20;~i;i--) if(f[u][i]^f[v][i]) u=f[u][i],v=f[v][i];return f[u][0];
    };
    auto go=[&](int u,int v,int k){
        k=dep[v]-dep[u]-k;
        for(int i=20;~i;i--) if(k>>i&1) v=f[v][i];return v;
    };
    int lst=0;while(m--){
        int L=read()^lst,R=read()^lst,u=read()^lst,v=read()^lst,w=lca(u,v),k=read()^lst,val=R-L+1-query(rt[go(w,v,1)],1,n,L,R);
        if(val>=k){
            int l=1,r=dep[u]-dep[w],mid,res=0;
            auto check=[&](int x){return query(rt[go(w,u,x)],1,n,L,R)>=k;};            
            while(l<=r) check(mid=l+r>>1)?res=mid,l=mid+1:r=mid-1;cout<<(lst=go(w,u,res))<<'\n';
        }else{
            int l=1,r=dep[v]-dep[w]-1,mid,res=r+1;
            auto check=[&](int x){return R-L+1-query(rt[go(w,v,x+1)],1,n,L,R)>=k;};
            while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;cout<<(lst=go(w,v,res))<<'\n';
        }
    }
    return 0;
}
```
