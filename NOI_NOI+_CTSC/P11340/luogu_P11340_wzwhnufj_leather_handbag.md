## 思路

首先考虑 $51$ 分暴力，如果一个人可以拿到冠军，那么在其他排名里排名比他高的人也可以得到冠军，因为这个人可以先打败其他所有人再被那个人打败。

于是可以考虑构造一个集合，先让每个排名的第一加入集合，然后看如果有人在某个排名上比集合里的某个人高，则也可以加入集合，时间复杂度 $O(n\log n)$。

然后考虑正解，发现可以成为冠军的人一定是排名的某个前缀，因为不会出现**不能成为冠军的人**排名比**能成为冠军的人**靠前的情况，因为排名比**能成为冠军的人**靠前的人一定能成为冠军。

既然是前缀，则三个排名的前缀构成的集合一定相等，于是我们可以设分割线 $x$，排名大于 $x$ 的不能成为冠军，否则可以。

考虑把某个人在三个排名内最大的排名位置标记为 $+1$，发现分割线就在前缀长度和三倍标记前缀相等的位置，因为在这种情况下前面的人都可以成为冠军，发现他们的差满足单调行，可以二分他们的差，找到 $=0$ 的位置。

对于标记前缀和可以线段树维护，带二分时间复杂度 $O(n\log^2 n)$。考虑改成线段树二分，时间复杂度优化成 $O(n\log n)$。

对于排名改变的操作，用线段树先加回去，交换排名后再重新标记即可。

## 代码

```cpp
int n,q,x,y,p,op,a,rk[4][N];
struct tree{int l,r,v,add;}t[N<<2];
void pushup(int p){t[p].v=min(t[ls(p)].v,t[rs(p)].v);}
void pushdown(int p){
    if(t[p].add){
        t[ls(p)].add+=t[p].add;
        t[rs(p)].add+=t[p].add;
        t[ls(p)].v+=t[p].add;
        t[rs(p)].v+=t[p].add;
        t[p].add=0;
    }
}
void build(int p,int l,int r){
    t[p].l=l,t[p].r=r;
    if(l==r){t[p].v=l;return;}
    int mid=(l+r)>>1;
    build(ls(p),l,mid);
    build(rs(p),mid+1,r);
    pushup(p);
}
void change(int p,int l,int r,int d){
    if(t[p].l>=l&&t[p].r<=r){
        t[p].add+=d;
        t[p].v+=d;
        return;
    }
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(mid>=l) change(ls(p),l,r,d); 
    if(mid<r) change(rs(p),l,r,d);
    pushup(p);
}
int query(int p){
    if(t[p].l==t[p].r) return t[p].l;pushdown(p);
    if(t[ls(p)].v==0) return query(ls(p));
    return query(rs(p));
}
void solve(int d){
    change(1,max({rk[1][x],rk[2][x],rk[3][x]}),n,d);
    change(1,max({rk[1][y],rk[2][y],rk[3][y]}),n,d);
}
signed main(){
    read(n,q);
    rep(i,1,3) rep(j,1,n) read(a),rk[i][a]=j;
    build(1,1,n);
    rep(i,1,n) change(1,max({rk[1][i],rk[2][i],rk[3][i]}),n,-1);
    rep(i,1,q){
        read(op,p);
        if(op==1){
            if(rk[1][p]<=query(1)) cout<<"DA\n";
            else cout<<"NE\n";
        }else{
            read(x,y);solve(1);
            swap(rk[p][x],rk[p][y]);
            solve(-1);
        }
    }
    return 0;
}
```
