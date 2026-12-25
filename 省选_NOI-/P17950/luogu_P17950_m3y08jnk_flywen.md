一道思维难度和实现难度均较低的清新数据结构题，场切了，我来详细记录一下赛时思路，感觉非常自然。

相当于我们需要维护每个位置的等价类，可以考虑使用并查集，于是我们可以轻松得到一个 $O(nm\alpha(n))$ 的暴力。

::::info[code]
```cpp
#define N 100010
#define ll long long

int n,m;
int fa[N],sz[N];
vector<int>vec[N];

int find(int x){
    if(fa[x]!=x)fa[x]=find(fa[x]);
    return fa[x];
}

void bf(){
    for(int i=1;i<=n;++i)fa[i]=i;
    while(m--){
        int o,l,r;read(o);read(l);read(r);
        if(o==1){
            for(int i=l,j=r;i<=j;++i,--j){
                fa[find(i)]=find(j);
            }
        }
        else{
            int ql,qr;read(ql),read(qr);
            if(qr-ql+1!=r-l+1){printf("Not equal\n");continue;}
            bool flag=1;
            for(int i=0;l+i<=r;++i){
                flag&=find(l+i)==find(ql+i);
                if(!flag)break;
            }
            if(flag)printf("Equal\n");
            else printf("Unknown\n");
        }
    }
}
```
::::

既然题面提示我们是字符串，那么对于查询，显然可以使用哈希来快速判断区间是否相等。因为肯定要支持修改，不妨使用经典的线段树维护区间哈希。

对于修改比较麻烦，但是注意到如果我们使用启发式合并，每个数至多被修改 $O(\log n)$ 次。既然有均摊保障，我们考虑如何快速找出需要被合并的位置。

不妨先思考何时不用修改，当且仅当区间是回文的，可以使用线段树维护正反哈希。那么进一步，最靠区间边界的合并位置 $l+k$ 和 $r-k$ 满足 $[l,l+k-1]$ 与反过来的 $[r-k+1,r]$ 不同。这显然具有单调性，直接二分。

时间复杂度 $O(n+m\alpha(n)+m\log^2n)$。

实现上注意不要使用自然溢出，记得双哈希，其他没什么难的，场上 20 分钟就写完过了。

::::info[code]
```cpp
#define N 100010
#define ll long long
#define P 1000000007 
#define b1 131
#define b2 97

int n,m;
int fa[N],sz[N];
vector<int>vec[N];

namespace Solve{

ll pw1[N],pw2[N];

struct node{
    int l,r;
    ll h1,h2;
    ll fh1,fh2;
}seg[N<<2];

inline node merge(node lx,node rx){
    node res;
    res.l=lx.l,res.r=rx.r;
    res.h1=(lx.h1*pw1[rx.r-rx.l+1]%P+rx.h1)%P;
    res.h2=(lx.h2*pw2[rx.r-rx.l+1]%P+rx.h2)%P;
    res.fh1=(lx.fh1+rx.fh1*pw1[lx.r-lx.l+1]%P)%P;
    res.fh2=(lx.fh2+rx.fh2*pw2[lx.r-lx.l+1]%P)%P;
    return res;
}

inline void build(int x,int l,int r){
    if(l==r){
        seg[x].l=l,seg[x].r=r;
        seg[x].h1=seg[x].h2=seg[x].fh1=seg[x].fh2=l;
    }
    else{
        int mid=l+r>>1;
        build(x<<1,l,mid);
        build(x<<1|1,mid+1,r);
        seg[x]=merge(seg[x<<1],seg[x<<1|1]);
    }
}

inline void modify(int x,int p,int v){
    if(seg[x].l==seg[x].r){
        seg[x].h1=seg[x].h2=seg[x].fh1=seg[x].fh2=v;
        return;
    }
    int mid=seg[x].l+seg[x].r>>1;
    if(p<=mid)modify(x<<1,p,v);
    else modify(x<<1|1,p,v);
    seg[x]=merge(seg[x<<1],seg[x<<1|1]);
}

inline node qry(int x,int ql,int qr){
    if(ql<=seg[x].l&&seg[x].r<=qr)return seg[x];
    int mid=seg[x].l+seg[x].r>>1;
    if(qr<=mid)return qry(x<<1,ql,qr);
    if(ql>mid)return qry(x<<1|1,ql,qr);
    return merge(qry(x<<1,ql,qr),qry(x<<1|1,ql,qr));
}

inline void unite(int x,int y){
    x=fa[x],y=fa[y];
    if(x==y)return;
    if(sz[x]<sz[y])swap(x,y);
    sz[x]+=sz[y];
    for(auto u:vec[y]){
        fa[u]=x;
        modify(1,u,x);
        vec[x].push_back(u);
    }
    vec[y].clear();
    //vec[y].shrink_to_fit();
}

void solve(){
    pw1[0]=pw2[0]=1;
    for(int i=1;i<=n;++i){
        fa[i]=i;sz[i]=1;
        vec[i].push_back(i);
        pw1[i]=pw1[i-1]*b1%P;
        pw2[i]=pw2[i-1]*b2%P;
    }
    build(1,1,n);
    while(m--){
        int o,l,r;read(o);read(l);read(r);
        if(o==1){
            if(l==r)continue;
            int len=(r-l+1)>>1,lft=1;
            while(1){
                node q1=qry(1,l,l+len-1),q2=qry(1,r-len+1,r);
                if(q1.h1==q2.fh1&&q1.h2==q2.fh2)break;
                int rgt=len;
                while(lft<rgt){
                    int mid=lft+rgt>>1;
                    q1=qry(1,l,l+mid-1),q2=qry(1,r-mid+1,r);
                    if(q1.h1==q2.fh1&&q1.h2==q2.fh2)lft=mid+1;
                    else rgt=mid;
                }
                unite(l+rgt-1,r-rgt+1);
                lft=rgt+1;
            }
        }
        else{
            int ql,qr;read(ql);read(qr);
            if(qr-ql+1!=r-l+1){printf("Not equal\n");continue;}
            node q1=qry(1,l,r),q2=qry(1,ql,qr);
            if(q1.h1==q2.h1&&q1.h2==q2.h2)printf("Equal\n");
            else printf("Unknown\n");
        }
    }
}

}
```
::::
