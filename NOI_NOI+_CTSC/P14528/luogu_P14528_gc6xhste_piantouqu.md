~~感谢这道题帮我净化了被单侧递归线段树污染的大脑。~~

我们可以将一段区间分为三段：

1. 在第一个 $h_i\ge H$ 前；
2. 在第一个 $h_i\ge H$ 和最后一个 $h_i\ge H$ 之间；
3. 在最后一个 $h_i\ge H$ 后。

第二段可以直接用可持久化权值线段树处理，这个复杂度是 $O(\log n)$ 的。

第一段和第三段是本质相同的，故这里只讲第一段的做法。

~~我们直接单侧递归线段树~~。我们可以先用单调栈预处理出每个位置到下一个比它大的位置之间的贡献（因为高度都不大于 $H$，那么可以装水的位置都装满了），然后就可以用倍增在 $O(\log n)$ 获得第一段的答案。

然后就是一些 corner case 了，这个不难处理，具体实现可以看代码。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
using namespace std;
const int N=5e5+15,mod=998244353,inf=1e9;
namespace I_O {
//快读
} using namespace I_O;

int n,q,c;
int a[N];
namespace HJT{
#define ls (t[u].l)
#define rs (t[u].r)
    int tot,rt[N];
    struct Tree{
        int l,r;
        int v,w;
    }t[N*40];

    inline int New(int x){
        t[++tot]=t[x];
        return tot;
    }

    inline void update(int&u,int l,int r,int x){
        u=New(u);
        t[u].v++,t[u].w+=x;
        if(l==r) return ;
        int mid=(l+r)>>1;
        if(x<=mid) update(ls,l,mid,x);
        else update(rs,mid+1,r,x);
    }

    inline int query(int u,int v,int l,int r,int x){
        if(!u) return 0;
        if(r<=x) return (x*t[u].v-t[u].w)-(x*t[v].v-t[v].w);
        int mid=(l+r)>>1;
        if(x>mid) return query(ls,t[v].l,l,mid,x)+query(rs,t[v].r,mid+1,r,x);
        return query(ls,t[v].l,l,mid,x);
    }
}using namespace HJT;
int nxt[19][N],pre[19][N];
int v1[19][N],v2[19][N],sum[N];
vector<int> st;

signed main(){
    cin>>n>>q>>c;
    rep(i,1,n) cin>>a[i],update(rt[i]=rt[i-1],1,inf,a[i]),sum[i]=sum[i-1]+a[i];
    rep(i,1,n){
        while(!st.empty()&&a[st.back()]<=a[i])
            nxt[0][st.back()]=i,
            v1[0][st.back()]=1ll*(i-st.back()-1)*a[st.back()]-(sum[i-1]-sum[st.back()]),
            st.pop_back();
        st.emplace_back(i);
    }
    st.clear();
    dep(i,n,1){
        while(!st.empty()&&a[st.back()]<=a[i])
            pre[0][st.back()]=i,
            v2[0][st.back()]=1ll*(st.back()-i-1)*a[st.back()]-(sum[st.back()-1]-sum[i]),
            st.pop_back();
        st.emplace_back(i);
    }
    rep(k,1,18) rep(i,1,n){
        nxt[k][i]=nxt[k-1][nxt[k-1][i]];
        v1[k][i]=v1[k-1][i]+v1[k-1][nxt[k-1][i]];
        pre[k][i]=pre[k-1][pre[k-1][i]];
        v2[k][i]=v2[k-1][i]+v2[k-1][pre[k-1][i]];
    }
    int lt=0,ans=0;
    while(q--){
        int l,r,h;cin>>l>>r>>h;
        if(c) l^=lt,r^=lt,h^=lt;
        lt=0;
        dep(i,18,0) if(nxt[i][l]&&nxt[i][l]<=r&&a[nxt[i][l]]<=h)
            lt+=v1[i][l],l=nxt[i][l];
        if(nxt[0][l]&&nxt[0][l]<=r&&a[l]<=h)
            lt+=v1[0][l],l=nxt[0][l];
        dep(i,18,0) if(pre[i][r]&&pre[i][r]>=l&&a[pre[i][r]]<=h)
            lt+=v2[i][r],r=pre[i][r];
        if(pre[0][r]&&pre[0][r]>=l&&a[r]<=h)
            lt+=v2[0][r],r=pre[0][r];
        if(l<r) lt+=query(rt[r],rt[l-1],1,inf,h);
        ans^=lt;
    }
    cout<<ans<<'\n';
    return 0;
}
```
::::
