由于这题时间空间限制十分宽泛，所以笔者直接使用了较为暴力的做法。

先转成前缀和，$\sum_{i=l_1}^{r_1}\sum_{j={l_2}}^{r_2}a_ib_j=(s_{r_1}-s_{l_1-1})(t_{r_2}-t_{l_2-1})$，其中 $s_i=\sum_{j=1}^ia_j,t_i\sum_{j=1}^ib_j$。

我们先将 $s_r-s_{l-1}$ 和 $t_r-t_{l-1}$ 的前 $k$ 大和前 $k$ 小求出来。以求 $s_{r}-s_{l-1}$ 的前 $k$ 大为例，我们用主席树维护每个前缀中 $s_i$ 的第 $k$ 小，并将所有 $s_r$ 与他前边最小的 $s_{l-1}$ 配对加入大根堆，每次取出 $s_r-s_{l-1}$ 最大的那对 $(s_r,s_{l-1})$，并将 $s_r$ 与其前缀中比 $s_{l-1}$ 次小的 $s_{l'-1}$ 配对加入堆中。

最终将两组前 $k$ 大，两组前 $k$ 小用堆按乘法揉起来，做法是相同的，只不过不用主席树。

然而这样有个问题，就是当 $n$ 较小时前 $k$ 大和前 $k$ 小会有重合，那 $n$ 都很小了，直接暴力求出所有 $s_r-s_{l-1},t_r-t_{l-1}$ 并用堆即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mid (l+r>>1)
using namespace std;
const int N=1e5+5,M=N*40,S=1e8+5;
int T,n,m,k,C,D,E1,E2,F;
int a[N],b[N],x[2][N],y[2][N];
vector<ll> ans,c,d;
int rt[N],ls[M],rs[M],w[M],tot;
struct node{ll w;int x,y;};
bool operator<(node x,node y){return x.w<y.w;}
priority_queue<node>q;
void upd(int&p,int lp,int l,int r,int x){
    w[p=++tot]=w[lp]+1;if(l==r)return;
    if(x<=mid)rs[p]=rs[lp],upd(ls[p],ls[lp],l,mid,x);
    else ls[p]=ls[lp],upd(rs[p],rs[lp],mid+1,r,x);
}int ask1(int p,int l,int r,int k){
    if(l==r)return l;
    if(w[ls[p]]>=k)return ask1(ls[p],l,mid,k);
    return ask1(rs[p],mid+1,r,k-w[ls[p]]);
}int ask2(int p,int l,int r,int k){
    if(l==r)return l;
    if(w[rs[p]]>=k)return ask2(rs[p],mid+1,r,k);
    return ask2(ls[p],l,mid,k-w[rs[p]]);
}void sol1(int*s,int*ans){
    tot=0;while(q.size())q.pop();
    for(int i=1;i<=n;++i)
        upd(rt[i],rt[i-1],-S,S,s[i-1]),
        q.push((node){s[i]-ask1(rt[i],-S,S,1),1,i});
    for(int i=1;i<=k;++i){
        node u=q.top();q.pop();
        ans[i]=u.w;if(u.x==u.y)continue;
        q.push((node){s[u.y]-ask1(rt[u.y],-S,S,u.x+1),u.x+1,u.y});
    }
}void sol2(int*s,int*ans){
    tot=0;while(q.size())q.pop();
    for(int i=1;i<=n;++i)
        upd(rt[i],rt[i-1],-S,S,s[i-1]),
        q.push((node){ask2(rt[i],-S,S,1)-s[i],1,i});
    for(int i=1;i<=k;++i){
        node u=q.top();q.pop();
        ans[i]=-u.w;if(u.x==u.y)continue;
        q.push((node){ask2(rt[u.y],-S,S,u.x+1)-s[u.y],u.x+1,u.y});
    }
}void sol3(int*s,int*t){
    while(q.size())q.pop();
    for(int i=1;i<=k;++i)
        q.push((node){(ll)s[i]*t[1],1,i});
    for(int i=1;i<=k;++i){
        if(q.empty())break;
        node u=q.top();q.pop();
        ans.push_back(u.w);if(u.x==k)continue;
        q.push((node){(ll)s[u.y]*t[u.x+1],u.x+1,u.y});
    }
}void solve(){
    cin>>n>>k>>a[1]>>b[1]>>C>>D>>E1>>E2>>F;
    for(int i=2;i<=n;++i)
        a[i]=(C*a[i-1]+D*b[i-1]+E1)%F,
        b[i]=(D*a[i-1]+C*b[i-1]+E2)%F;
    for(int i=2,r=0,s=0,R,S;i<=n;++i)
        R=(C*r+D*s+E1)%2,S=(D*r+C*s+E2)%2,
        (r=R)&&(a[i]*=-1),(s=S)&&(b[i]*=-1);
    for(int i=1;i<=n;++i)
        a[i]+=a[i-1],b[i]+=b[i-1];
    if(n<=1000){
        m=0;
        for(int i=1;i<=n;++i)
            for(int j=i;j<=n;++j)
                c.push_back(a[j]-a[i-1]),
                d.push_back(b[j]-b[i-1]),
                ++m;
        while(q.size())q.pop();
        sort(d.begin(),d.end());
        reverse(d.begin(),d.end());
        for(int i=0;i<c.size();++i)
            if(c[i]>=0)q.push((node){c[i]*d[0],0,i});
            else q.push((node){c[i]*d[m-1],m-1,i});
        for(int i=1;i<=k;++i){
            node u=q.top();q.pop();
            if(i==k)cout<<u.w<<'\n';
            if(c[u.y]>=0){
                if(u.x<m-1)q.push((node){c[u.y]*d[u.x+1],u.x+1,u.y});
            }else{
                if(u.x>0)q.push((node){c[u.y]*d[u.x-1],u.x-1,u.y});
            }
        }c.clear(),d.clear();
        return;
    }
    sol1(a,x[0]),sol1(b,x[1]);
    sol2(a,y[0]),sol2(b,y[1]);
    sol3(x[0],x[1]),sol3(y[0],y[1]);
    sort(ans.begin(),ans.end()),reverse(ans.begin(),ans.end());
    cout<<ans[k-1]<<'\n',ans.clear();
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;for(int t=1;t<=T;++t)
        cout<<"Case #"<<t<<": ",solve();
    return 0;
}
```
