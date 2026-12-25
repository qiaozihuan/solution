# [P14255](https://www.luogu.com.cn/problem/P14255)

思路：首先贪心的考虑，我们能从 $i$ 坐车直接到达 $j$，就绝不会从 $i-1$ 出发。因此我们考虑设 $f_{i}$ 为从 $i$ 坐车能直接到达的最近的点，我们每次停开操作相当于 $f_{i}=\max(f_{i},r+1),i\in[l,r]$。先别急着上吉司机，我们不难发现 $f_{i}$ 是严格非降的。因此区间取 $\max$ 我们可以使用线段树上二分 + 区间覆盖实现。接下来处理查询操作，分为两种情况一种是 $f_{i} \le r$，可以坐车直接到达 $r$。另一种是 $f_{i}>r$，需要多一段代价的。第一种情况直接在线段树上二分，找到在 $[1,l]$ 中最后一个 $f_{x} \le r$，第二种情况直接在线段树上维护即可，最后答案即为 $\min(p_{r}-p_{x},\min_{i=x+1}^{l}p_{f_{i}}-p_{i})$。

### code

```cpp
int n,m;
int P[N];
struct segtree{
    struct node{
        int l,r;
        int f,minnf;
        int cover;
        int minn;
    }t[N<<2];
    #define ls (p<<1)
    #define rs (p<<1|1)
    inline void pushup(int p){
        t[p].minn=min(t[ls].minn,t[rs].minn);
        t[p].minnf=min(t[ls].minnf,t[rs].minnf);
    }
    inline void pushdown(int p){
        if(t[p].cover!=-1){
            t[ls].cover=t[rs].cover=t[p].cover;
            t[ls].minn=P[t[p].cover]-P[t[ls].r];
            t[rs].minn=P[t[p].cover]-P[t[rs].r];
            t[ls].minnf=t[rs].minnf=t[p].cover;
            t[p].cover=-1;
        }
    }
    void build(int p,int l,int r){
        t[p].l=l,t[p].r=r,t[p].cover=-1;
        if(l==r) {
            t[p].minn=P[l+1]-P[l];
            t[p].minnf=l+1;
            return;
        }
        int mid=t[p].l+t[p].r>>1;
        build(ls,l,mid),build(rs,mid+1,r);
        pushup(p);
    }
    void cover(int p,int l,int r,int v){
        if(l<=t[p].l&&r>=t[p].r){
            t[p].minn=P[v]-P[t[p].r];
            t[p].minnf=v;
            t[p].cover=v;
            return;
        }
        pushdown(p);
        int mid=t[p].l+t[p].r>>1;
        if(l<=mid) cover(ls,l,r,v);
        if(r> mid) cover(rs,l,r,v);
        pushup(p);
    }
    int query(int p,int l,int r){
        if(l<=t[p].l&&r>=t[p].r){
            return t[p].minn;
        }
        pushdown(p);
        int mid=t[p].l+t[p].r>>1;
        int res=2e9+5;
        if(l<=mid) res=min(res,query(ls,l,r));
        if(r> mid) res=min(res,query(rs,l,r));
        return res;
    }
    int query_r(int p,int l,int r,int v){
        if(t[p].l>r||t[p].r<l) return 0;
        if(t[p].l==t[p].r) {
            if(t[p].minnf>v) return 0;
            return t[p].l;
        }
        pushdown(p);
        if(t[rs].minnf<=v){
            int res=query_r(rs,l,r,v);
            if(res==0) return query_r(ls,l,r,v);
            return res;
        }
        return query_r(ls,l,r,v);
    }
    void solve1(int l,int r){
        int pos=query_r(1,l,r,r+1);
        if(pos==0) return;
        cover(1,l,pos,r+1);
    }
    void solve2(int l,int r){
        int pos=query_r(1,1,l,r);
        int ans=2e9;
        if(pos!=0){
            ans=min(ans,P[r]-P[pos]);
        }
        ans=min(ans,query(1,pos+1,l));
        if(ans>=1000000000){
            write(-1);
        }else  write(ans);
        putchar('\n');
    }
}BIT;
inline void solve(){
    read(n,m);
    for(int i=1;i<=n;++i) read(P[i]);
    P[n+1]=2e9+5;
    BIT.build(1,1,n);
    for(int i=1;i<=m;++i){
        int opt,l,r;
        read(opt,l,r);
        if(opt==1) BIT.solve1(l,r);
        else BIT.solve2(l,r);
    }
}
```
