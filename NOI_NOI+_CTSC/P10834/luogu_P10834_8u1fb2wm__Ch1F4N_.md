评价：比较中规中矩的线段树合并题，可以用动态 dp 相关技巧做到更优，不过没有必要。

考虑维护正方形的半条斜对角线上的黑白情况，不难发现的是这条线上黑白一定在形如 $\sqrt 2$ 乘整数 $k$ 的点上交替，且区间 $[\sqrt 2 \times (k-1),\sqrt 2 \times k]$ 的贡献为 $4 \times k^2 - 4 \times (k-1)^2$，考虑将这样的区间看成线段树上一个点，并将贡献作为其权值，那么考虑在线段树合并的过程中计算贡献，更新权值即可，注意这里线段树上带区间翻转标记用来维护图形的异或，合并过程中遇到某个左右儿子均没有标记的点需要直接将这个点的标记打在需要合并的节点上。

时空复杂度 $O(n \log n)$，使用 top tree 与动态 dp 可以将空间优化到线性，且时间复杂度仍然为 $O(n \log n)$，这个做法以后再讲。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxv = 1e6+114;
const int top = 1e6;
const int maxn = 1e5+114;
int pre[maxv];
int tr[maxn*70],tag[maxn*70];//0 无标记 1 标记翻转
int ls[maxn*70],rs[maxn*70];
int rt[maxn<<1];
int tot,n;
void pushdown(int cur,int lt,int rt){
    if(ls[cur]==0) ls[cur]=++tot;
    if(rs[cur]==0) rs[cur]=++tot;
    if(tag[cur]==1){
        int mid=(lt+rt)>>1;
        tr[ls[cur]]=pre[mid]-pre[lt-1]-tr[ls[cur]];
        tag[ls[cur]]^=1;
        tr[rs[cur]]=pre[rt]-pre[mid]-tr[rs[cur]];
        tag[rs[cur]]^=1;
        tag[cur]=0;
    }
}
void pushup(int cur){
    tr[cur]=tr[ls[cur]]+tr[rs[cur]];
}
int ans;
int merge(int a,int b,int lt,int rt){
    if(lt==rt){
        ans+=min(tr[a],tr[b]);
        if(tag[b]!=0){
            tr[a]=pre[rt]-pre[lt-1]-tr[a];
            tag[a]^=1;
            tag[b]=0;
        }
        return a;
    }
    if(ls[a]==0&&rs[a]==0){
        if(tr[a]!=0) ans+=tr[b];
        if(tag[a]!=0){
            tr[b]=pre[rt]-pre[lt-1]-tr[b];
            tag[b]^=1;
            tag[a]=0;
        }
        return b;
    }
    if(ls[b]==0&&rs[b]==0){
        if(tr[b]!=0) ans+=tr[a];
        if(tag[b]!=0){
            tr[a]=pre[rt]-pre[lt-1]-tr[a];
            tag[a]^=1;
            tag[b]=0;
        }
        return a;
    }
    int mid=(lt+rt)>>1;
    pushdown(a,lt,rt),pushdown(b,lt,rt);
    ls[a]=merge(ls[a],ls[b],lt,mid);
    rs[a]=merge(rs[a],rs[b],mid+1,rt);
    pushup(a);
    return a;
}
void cover(int cur,int lt,int rt,int l,int r){
    if(l<=lt&&rt<=r){
        tr[cur]=pre[rt]-pre[lt-1]-tr[cur];
        tag[cur]^=1;
        return ;
    }
    pushdown(cur,lt,rt);
    int mid=(lt+rt)>>1;
    if(l<=mid) cover(ls[cur],lt,mid,l,r);
    if(r>mid) cover(rs[cur],mid+1,rt,l,r);
    pushup(cur);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(int i=1;i<maxv;i++) pre[i]=i*i;
    cin>>n;
    for(int i=1;i<=n;i++) rt[i]=++tot;
    for(int i=1;i<=n;i++){
        int a;
        cin>>a;
        a/=2;
        cover(rt[i],1,top,1,a);
    }
    for(int i=1;i<n;i++){
        int x,y;
        cin>>x>>y;
        ans=0;
        rt[i+n]=merge(rt[x],rt[y],1,top);
        cout<<ans*4<<'\n';
    }
    return 0;
}

```
