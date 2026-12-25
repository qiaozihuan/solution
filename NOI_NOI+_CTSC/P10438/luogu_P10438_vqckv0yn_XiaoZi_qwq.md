考虑朴素 dp。记 $f_i$ 表示到达 $i$ 点的最小代价，如果 $i$ 属于某一个施工区间，那么 $f_i=+\infty$。

不考虑施工区间（下文简称”区间“）时，转移显然：$f_i\leftarrow \min(f_{i-1}+A,f_{i-D}+B)$。注意到这个 $i-D$ 的转移比较难优化，于是考虑在模 $D$ 意义下考虑下标（下文下标默认是在模 $D$ 意义下的下标，区间如果为空则表示其补集）。将方程写为 $f_i\leftarrow (f_{i-1}+A,f_i+B)$。不妨考虑钦定每一个点一开始都只用走一步的策略，也就是定义 $g_i=f_i+Ai$，那么转移可以进一步简化为 $g_i\leftarrow \min(g_{i-1},g_i+B-DA)$。

对 $B-DA$ 的正负性进行讨论：

- 若 $B-DA\le 0$：那么我们会尽可能优先进行第二步转移。当且仅当一个位置为区间覆盖了才会使用第一种转移；
- 若 $B-DA>0$：那么我们会尽可能优先进行第一步转移。当且仅当一个区间后第一个没被覆盖的位置，也就是 $R_i+1$，会进行第一种转移。

那么记最后一次处理到的位置为 $u$。当 $u$ 要移动到另一个位置 $v$ 时，要先处理 $[u,v]$ 内的 $f_i=+\infty$ 的位置。这可以先离散化坐标然后用线段树维护 $f_i$ 时利用线段树二分找到第一个 $f_i=+\infty$ 的下标 $i$ 和它属于的极长段的另一端。将这个区间覆盖为 $i-1$ 的值即可。同时，还需要对 $[u,i]$ 进行转移。维护完这些位置后，就只剩下若干整周期的转移和一个不完整的周期的转移，是简单的。

操作区间时先判断当前区间长度是否大于等于 $D$，如果是那么之后的询问都无解，直接退出。否则就在线段树上对对应区间做区间覆盖。然后找到 $R_i$ 后（因为数组是循环的，所以也可能在它前面）第一个值不为 $+\infty$ 的下标，将 $u$ 更新到这里，然后**强制**进行一次 $g_i\leftarrow g_i+B-DA$ 的转移，因为它无法进行第一种转移。

询问直接在线段树上查找即可。

时间复杂度分析，区间在线段树上的覆盖操作只有 $O(n)$ 次，所以至多进行 $O(n)$ 次线段树二分和线段树区间覆盖。因此时间复杂度均摊 $O((n+q)\log n)$，常数巨大。

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define Inf 3e18
#define Infty 5e18
#define Limit 1.5e18
#define For(i,s,t) for(int i=s;i<=t;++i)
#define Down(i,s,t) for(int i=s;i>=t;--i)
#define ls (i<<1)
#define rs (i<<1|1)
#define lowbit(x) ((x)&(-(x)))
#define End {printf("NO\n");exit(0);}
#define mp make_pair
#define pb push_back
#define ep emplace_back
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
inline void ckmx(int &x,int y){x=(x>y)?x:y;}
inline void ckmn(int &x,int y){x=(x<y)?x:y;}
inline void ckmx(ll &x,ll y){x=(x>y)?x:y;}
inline void ckmn(ll &x,ll y){x=(x<y)?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline int max(int x,int y){return x>y?x:y;}
inline ll min(ll x,ll y){return x<y?x:y;}
inline ll max(ll x,ll y){return x>y?x:y;}
char buf[1<<20],*p1,*p2;
#define gc() (p1 == p2 ? (p2 = buf + fread(p1 = buf, 1, 1 << 20, stdin), p1 == p2 ? EOF : *p1++) : *p1++)
#define read() ({\
    ll x = 0, f = 1;\
    char c = gc();\
    while(c < '0' || c > '9') f = (c == '-') ? -1 : 1, c = gc();\
    while(c >= '0' && c <= '9') x = x * 10 + (c & 15), c = gc();\
    f * x;\
})
void write(int x){
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
const int N=8e5+100;
int n,m,tot;
ll Ans[N],A,B,D,det;
struct Node{ll l,r;int id;}a[N];
struct Tree{int l,r;ll mn,mx,tag1,tag2;}t[N<<2];
void push_up(int i){
    t[i].mn=min(t[ls].mn,t[rs].mn);
    t[i].mx=max(t[ls].mx,t[rs].mx);
}
void upd1(int i,ll x){
    t[i].mn=t[i].mx=t[i].tag1=x;
    t[i].tag2=0;
}
void upd2(int i,ll x){
    t[i].mn+=x,t[i].tag2+=x;
    t[i].mx+=x;
}
void push_down(int i){
    if(t[i].tag1<Infty)
        upd1(ls,t[i].tag1),upd1(rs,t[i].tag1),t[i].tag1=Infty;
    if(t[i].tag2)
        upd2(ls,t[i].tag2),upd2(rs,t[i].tag2),t[i].tag2=0;
}
void build(int i,int l,int r){
    t[i].l=l,t[i].r=r,t[i].tag1=Infty,t[i].mn=t[i].mx=Inf;
    if(l==r) return;
    int mid=l+r>>1;
    build(ls,l,mid);
    build(rs,mid+1,r);
}
void update1(int i,int l,int r,ll k){
    if(l<=t[i].l && t[i].r<=r){
        upd1(i,k);
        return;
    }
    push_down(i);
    int mid=t[i].l+t[i].r>>1;
    if(l<=mid) update1(ls,l,r,k);
    if(mid<r) update1(rs,l,r,k);
    push_up(i);
}
void update2(int i,int l,int r,ll k){
    if(l<=t[i].l && t[i].r<=r){
        upd2(i,k);
        return;
    }
    push_down(i);
    int mid=t[i].l+t[i].r>>1;
    if(l<=mid) update2(ls,l,r,k);
    if(mid<r) update2(rs,l,r,k);
    push_up(i);
}
int query1(int i,int l,int r){
    if(t[i].mx<Limit) return -1;
    if(t[i].l==t[i].r) return t[i].l;
    push_down(i);
    int mid=t[i].l+t[i].r>>1,res=-1;
    if(l<=mid) res=query1(ls,l,r);
    if(mid<r && res==-1) res=query1(rs,l,r);
    return res;
}
int query2(int i,int l,int r){
    if(t[i].mn>=Limit) return -1;
    if(t[i].l==t[i].r) return t[i].l;
    push_down(i);
    int mid=t[i].l+t[i].r>>1,res=-1;
    if(l<=mid) res=query2(ls,l,r);
    if(mid<r && res==-1) res=query2(rs,l,r);
    return res;
}
ll query(int i,int x){
    if(t[i].l==t[i].r) return t[i].mn;
    push_down(i);
    int mid=t[i].l+t[i].r>>1;
    return x<=mid ? query(ls,x) : query(rs,x);
}
ll rk[N];
void solve(ll l,ll r){
    if(l>r) return;
    int x=lower_bound(rk,rk+tot,l%D)-rk,y=lower_bound(rk,rk+tot,r%D)-rk;
    int L=x,R=(r-l>=D ? (x+tot)%(tot+1) : y);
    if(L>R){
        while(L<=tot){
            int ql=query1(1,L,tot);
            if(ql!=L)
                update2(1,L,(ql==-1 ? tot : ql-1),det);
            if(ql==-1) break;
            int qr=query2(1,ql,tot);
            if(qr==-1) qr=tot+1;
            --qr;
            ll val=query(1,(ql+tot)%(tot+1));
            update1(1,ql,qr,val);
            L=qr+1;
        }
        L=0;
    }
    int tim=0;
    while(L<=R){
        int ql=query1(1,L,R);
        if(ql!=L)
            update2(1,L,(ql==-1 ? R : ql-1),det);
        if(ql==-1) break;
        int qr=query2(1,ql,R);
        if(qr==-1) qr=R+1;
        --qr;
        ll val=query(1,(ql+tot)%(tot+1));
        update1(1,ql,qr,val);
        L=qr+1;
    }
    if(r-l<D) return;
    l+=D;
    ll k=(r-l)/D;
    if(k)
        update2(1,0,tot,det*k);
    if(x<=y) 
        update2(1,x,y,det);
    else 
        update2(1,x,tot,det),update2(1,0,y,det); 
}
void solve1(ll l,ll r){
    if(l>r) return;
    int x=lower_bound(rk,rk+tot,l%D)-rk,y=lower_bound(rk,rk+tot,r%D)-rk;
    int L=x,R=(r-l>=D ? (x+tot)%(tot+1) : y);
    ll v=query(1,lower_bound(rk,rk+tot,(l-1)%D)-rk);
    if(L>R){
        while(L<=tot){
            int ql=query1(1,L,tot);
            if(ql!=L)
                update1(1,L,(ql==-1 ? tot : ql-1),v);
            if(ql==-1) break;
            int qr=query2(1,ql,tot);
            if(qr==-1) qr=tot+1;
            --qr;
            update1(1,ql,qr,v);
            L=qr+1;
        }
        L=0;
    }
    int tim=0;
    while(L<=R){
        int ql=query1(1,L,R);
        if(ql!=L)
            update1(1,L,(ql==-1 ? R : ql-1),v);
        if(ql==-1) break;
        int qr=query2(1,ql,R);
        if(qr==-1) qr=R+1;
        --qr;
        update1(1,ql,qr,v);
        L=qr+1;
    }
    if(r-l<D) return;
    l+=D;
    ll k=(r-l)/D;
    if(k)
        update1(1,0,tot,v);
    if(x<=y) 
        update1(1,x,y,v);
    else 
        update1(1,x,tot,v),update1(1,0,y,v); 
}
int nxt(int x){
    if(query(1,x)<Limit) return x;
    int l=query2(1,x,tot);
    if(l!=-1) return l;
    if(query(1,0)<Limit) return 0;
    l=query2(1,0,x-1);
    return l;
}
int main()
{
    n=read(),m=read();
    D=read(),A=read(),B=read();
    int cnt=n+m;
    For(i,1,n){
        a[i].l=read(),a[i].r=read(),a[i].id=0;
        rk[tot++]=a[i].l%D;
        rk[tot++]=a[i].r%D;
        rk[tot++]=(a[i].r+1)%D;
    }
    For(i,1,m){
        a[i+n].l=a[i+n].r=read(),a[i+n].id=i;
        rk[tot++]=a[i+n].l%D;
        Ans[i]=Inf;
    }
    rk[tot++]=0;
    sort(a+1,a+cnt+1,[](Node x,Node y){return x.l<y.l || (x.l==y.l && x.id<y.id);});
    sort(rk,rk+tot);
    tot=unique(rk,rk+tot)-rk-1;
    ll nw=0;
    det=B-A*D;
    build(1,0,tot);
    update1(1,0,0,0);
    For(i,1,cnt){
        if(a[i].id!=0 && a[i].l<nw) continue;
        if(a[i].id==0 && a[i].r<nw) continue;
        if((a[i].id==0 && a[i].r-a[i].l+1>=D) || t[1].mn>=Limit) break;
        if(det<=0)
            solve(nw+1,a[i].l-(a[i].id==0));
        else
            solve1(nw+1,a[i].l-(a[i].id==0));
        nw=a[i].l-(a[i].id==0);
        int x=lower_bound(rk,rk+tot,a[i].l%D)-rk,y=lower_bound(rk,rk+tot,a[i].r%D)-rk;
        if(a[i].id)
            Ans[a[i].id]=query(1,x)+A*a[i].l;
        else{
            if(x<=y) update1(1,x,y,Inf);
            else{
                update1(1,x,tot,Inf);
                update1(1,0,y,Inf);
            }
            y=(y+1)%(tot+1);
            if(query(1,y)>Limit){
                y=(y+tot)%(tot+1);
                int pos=nxt(y);
                if(pos==-1) break;
                nw=a[i].r+(pos>y ? rk[pos]-rk[y] : D-rk[y]+rk[pos]);
                y=pos;
            }
            else
                nw=a[i].r+1;
            update2(1,y,y,det);
        }
    }
    For(i,1,m) printf("%lld\n",(Ans[i]>Limit ? -1 : Ans[i]));
    return 0;
}
```
