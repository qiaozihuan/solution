首先非常容易观察到这是在建线段树。然后考虑两个操作的贡献。

::::info[操作二]{open}
考虑到编号连续的一些节点他们管辖的叶子节点编号也一定连续，所以你只需要求出这段中最小的 $l$ 和最大的 $r$ 就做完了。

普通线段树来的。
::::

::::info[操作一]{open}
为了方便，你将 $u$ 的单点操作一描述成对于 $u$ 管辖的叶子节点的做加法。这样我们查询的时候只要查叶子节点的 $\sum$ 就可以了。

然后考虑如何快速计算贡献，如果 $u$ 的子树不完全在本次操作区间 $[l,r]$ 中的话，你就对 $u$ 管辖的叶子节点做区间加；否则你将 $u$ 子树内的叶子节点全部计算贡献，即对 $u$ 子树内的叶子节点 $v$ 做加 $k\times (dep_{v}-dep_{u}+1)$，你考虑首先对区间内所有叶子节点减 $(dep_u-1)$，然后对 $u$ 打上一个标记表示：$u$ 管辖的所有叶子节点加上自己的 $dep$。于是乎就做完了。

复杂度的话，你考虑每个深度只会被走 $O(1)$ 次，所以你跳跃次数是 $O(\log n)$ 的。
::::

按照这个直接写你得到了一坨巨屎。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100010,inf=1e18,mod=998244353;

inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }   
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}

int n,q;
int lson[N<<2],rson[N<<2];

struct SegementTree{
    int w[N<<2],tag1[N<<2],tag2[N<<2];
    int b[N<<2],dep[N<<2],sz[N<<2],fa[N<<2];
    int L[N<<2],R[N<<2];
    void build(int u,int l,int r){
        dep[u]=dep[fa[u]]+1;
        sz[u]=1;
        L[u]=l,R[u]=r;
        if(l==r){
            b[u]=dep[u];
            return;
        }
        int mid=(l+r)>>1;
        build(lson[u],l,mid);
        build(rson[u],mid+1,r);
        b[u]=b[lson[u]]+b[rson[u]];
        b[u]%=mod;
        sz[u]+=sz[lson[u]]+sz[rson[u]];
    }
    void pushup(int u){
        w[u]=w[lson[u]]+w[rson[u]];
        w[u]%=mod;
    }
    void pushdown(int u,int l,int r){
        int mid=(l+r)>>1;
        if(tag1[u]!=0){
            w[lson[u]]+=tag1[u]*(mid-l+1)%mod;
            w[lson[u]]%=mod;
            w[rson[u]]+=tag1[u]*(r-mid)%mod;
            w[rson[u]]%=mod;
            tag1[lson[u]]+=tag1[u];
            tag1[lson[u]]%=mod;
            tag1[rson[u]]+=tag1[u];
            tag1[rson[u]]%=mod;
            tag1[u]=0;
        }
        if(tag2[u]!=0){
            w[lson[u]]+=tag2[u]*b[lson[u]]%mod;
            w[lson[u]]%=mod;
            w[rson[u]]+=tag2[u]*b[rson[u]]%mod;
            w[rson[u]]%=mod;
            tag2[lson[u]]+=tag2[u];
            tag2[lson[u]]%=mod;
            tag2[rson[u]]+=tag2[u];
            tag2[rson[u]]%=mod;
            tag2[u]=0;
        }
    }
    void add(int u,int l,int r,int x,int y,int k){
        if(x<=l&&r<=y){
            w[u]+=(r-l+1)*k%mod;
            w[u]%=mod;
            tag1[u]+=k;
            tag1[u]%=mod;
            return;
        }
        int mid=(l+r)>>1;
        pushdown(u,l,r);
        if(x<=mid)add(lson[u],l,mid,x,y,k);
        if(y>mid)add(rson[u],mid+1,r,x,y,k);
        pushup(u);
    }
    void maketag(int u,int l,int r,int x,int k){
        if(u==x){
            w[u]=w[u]-(dep[u]-1)*(r-l+1)%mod*k%mod+mod;
            w[u]+=b[u]*k%mod;
            w[u]%=mod;
            tag1[u]-=(dep[u]-1)*k%mod;
            tag1[u]=(tag1[u]+mod)%mod;
            tag2[u]+=k;
            tag2[u]%=mod;
            return;
        }
        int mid=(l+r)>>1;
        pushdown(u,l,r);
        if(x<rson[u])maketag(lson[u],l,mid,x,k);
        else maketag(rson[u],mid+1,r,x,k);
        pushup(u);
    }
    int querysum(int u,int l,int r,int x,int y){
        if(x<=l&&r<=y)return w[u];
        int mid=(l+r)>>1;
        int res=0;
        pushdown(u,l,r);
        if(x<=mid)res+=querysum(lson[u],l,mid,x,y);
        res%=mod;
        if(y>mid)res+=querysum(rson[u],mid+1,r,x,y);
        res%=mod;
        return res;
    }
}T;

struct tree1{
    int minn[N<<3],maxn[N<<3];
    void build(int u,int l,int r){
        if(l==r){
            minn[u]=T.L[l];
            maxn[u]=T.R[l];
            return;
        }
        int mid=(l+r)>>1;
        build(u*2,l,mid);
        build(u*2+1,mid+1,r);
        minn[u]=min(minn[u*2],minn[u*2+1]);
        maxn[u]=max(maxn[u*2],maxn[u*2+1]);
    }
    int querymin(int u,int l,int r,int x,int y){
        if(x<=l&&r<=y)return minn[u];
        int res=inf;
        int mid=(l+r)>>1;
        if(x<=mid)res=min(res,querymin(u*2,l,mid,x,y));
        if(y>mid)res=min(res,querymin(u*2+1,mid+1,r,x,y));
        return res;
    }
    int querymax(int u,int l,int r,int x,int y){
        if(x<=l&&r<=y)return maxn[u];
        int res=0;
        int mid=(l+r)>>1;
        if(x<=mid)res=max(res,querymax(u*2,l,mid,x,y));
        if(y>mid)res=max(res,querymax(u*2+1,mid+1,r,x,y));
        return res;
    }
}t;

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read();
    for(int i=2;i<=2*n-1;i++){
        int x=read();
        T.fa[i]=x;
        if(lson[x])rson[x]=i;
        else lson[x]=i;
    }
    T.build(1,1,n);
    t.build(1,1,2*n-1);
    int q=read();
    while(q--){
        int op=read();
        if(op==1){
            int st=read(),ed=read(),v=read();
            int L=st;
            while(L<=ed){
                if(L+T.sz[L]-1<=ed){
                    T.maketag(1,1,n,L,v);
                    L=L+T.sz[L];
                }
                else{
                    int x=t.querymin(1,1,2*n-1,L,L);
                    int y=t.querymax(1,1,2*n-1,L,L);
                    T.add(1,1,n,x,y,v);
                    L++;
                }
            }
        }
        else if(op==2){
            int st=read(),ed=read(),v=read();
            int l=t.querymin(1,1,2*n-1,st,ed);
            int r=t.querymax(1,1,2*n-1,st,ed);
            T.add(1,1,n,l,r,v);
        }
        else{
            int l=read(),r=read();
            cout<<T.querysum(1,1,n,l,r)<<'\n';
        }
    }
    return 0;
}
/*
让我过吧，求求你了我什么都会做的。
*/
```
