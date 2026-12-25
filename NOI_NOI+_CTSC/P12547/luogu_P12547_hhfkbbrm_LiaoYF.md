## 做法

首先，所有 $1$ 一定要选。然后我们要选取一些 $-1$ 使得把 $1$ 和 $-1$ 画成折线图之后，始终在坐标轴上面，而且最后一个点是最高的。

**我们一定会贪心的从左到右选择 $-1$。** 证明（可能不是很对）：如果可以将一个前面没选的 $-1$ 选上，并且将一个后面没选的 $-1$ 去掉，那么我们一定会做这个调整。因为在前面的 $-1$ 可以使整个序列的最大前缀和下降，同时总和不变。如果调整了之后两个中间的某个 $-1$ 因为前缀的限制不行了，那么先用前面的和中间那个调整即可。

下文“受到后缀的限制”指即使后面的所有 $-1$ 都不选，选这个 $-1$ 也会使得后缀和为负。发现如果一个点受到了后缀的限制，那么后面的所有点都会受到后缀的限制而不能选。因此我们只要找到一个前缀，使得所有点都没有受到后缀的限制，然后对这个前缀做只考虑前缀的限制的情况即可。

只考虑前缀的限制怎么做？此时相当于每个 $-1$ 都需要前面有一个 $1$ 与它配对。考虑使用线段树维护，发现这个信息是可以合并的，即对于每个区间，维护已经配对了几对，还有几个没配对的 $0/1$，具体合并方式见代码。

如何找到所求的前缀？发现我们需要查询贪心的选的过程中，折线图的最高点。即有一个数 $t$ 初始为 $0$，对区间中的 $a_i$ 每次令 $t\gets \max(0,t+a_i)$，求 $t$ 的历史最值。这个操作是可以用矩阵维护或者用其它方式合并的，但是我当时并没有看出来。因此我写了 $O(\log n)$ 合并信息的单侧递归线段树。我们设 $\text{calc}(p,x)$ 表示进行线段树节点 $p$ 中的操作，且 $t$ 初始为 $x$ 的历史最值。那么如果 $x$ 比 $p$ 的左子区间中没有减掉的 $-1$ 少的话，右子区间是不变的，递归处理左子区间。否则左子区间就不存在没有减掉的 $-1$，左边的答案是不考虑对 $0$ chkmax 时的最大值加 $x$，递归处理右子区间。具体可以见代码。可以使用线段树上二分做到 $O(n\log^2 n)$。

## 代码
由于这个做法多一个 $\log$ 而且非常蠢，可能需要进行一些卡常。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define popcount(x) __builtin_popcountll(x)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const int INF=1e18;
const int N=500005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
int n,q,a[N];
struct IO{char buf[(1<<20)],*p1,*p2;char pbuf[(1<<20)],*pp;IO():p1(buf),p2(buf),pp(pbuf){}~IO(){fwrite(pbuf,1,pp-pbuf,stdout);}char gc(){if(p1==p2)p2=(p1=buf)+fread(buf,1,(1<<20),stdin);return p1==p2?' ':*p1++;}bool blank(char ch){return ch==' '||ch=='\n'||ch=='\r'||ch=='\t';}template<class T>void read(T&x){double tmp=1;bool sign=0;x=0;char ch=gc();for(;!(ch>='0'&&ch<='9');ch=gc())if(ch=='-')sign=1;for(;(ch>='0'&&ch<='9');ch=gc())x=x*10+(ch-'0');if(ch=='.')for(ch=gc();(ch>='0'&&ch<='9');ch=gc())tmp/=10.0,x+=tmp*(ch-'0');if(sign)x=-x;}void read(char*s){char ch=gc();for(;blank(ch);ch=gc());for(;!blank(ch);ch=gc())*s++=ch;*s=0;}void read(char&c){for(c=gc();blank(c);c=gc());}void push(const char&c){if(pp-pbuf==(1<<20))fwrite(pbuf,1,(1<<20),stdout),pp=pbuf;*pp++=c;}template<class T>void write(T x){if(x<0)x=-x,push('-');static T sta[35];T top=0;do{sta[top++]=x%10,x/=10;}while(x);while(top)push(sta[--top]+'0');}template<class T>void write(T x,char lastChar){write(x),push(lastChar);}}io;
struct segtree{
    //只考虑前缀的限制
    //看成1和-1配对
    struct Info{
        int val;//已经配了几对
        int t1,t2;//尚未配对的1/-1
        //可以合并
        Info operator + (Info y){
            Info res;
            res.val=val+y.val+min(t1,y.t2);
            if(t1>y.t2){
                res.t1=y.t1+(t1-y.t2);
            }else{
                res.t1=y.t1;
            }
            if(t1<y.t2){
                res.t2=t2+(y.t2-t1);
            }else{
                res.t2=t2;
            }
            return res;
        }
    }tr[4*N];
    void pushup(int p){
        tr[p]=tr[p*2]+tr[p*2+1];
    }
    void build(int p,int l,int r){
        if(l==r){
            if(a[l]==1){
                //tr[p].val=1;
                tr[p].t1=1;
                tr[p].t2=0;
            }else{
                //tr[p].val=0;
                tr[p].t1=0;
                tr[p].t2=1;
            }
            return;
        }
        int mid=(l+r)/2;
        build(p*2,l,mid);
        build(p*2+1,mid+1,r);
        pushup(p);
    }
    void modify(int p,int l,int r,int x,int c){
        if(l==r){
            if(c==1){
                tr[p].t1=1;
                tr[p].t2=0;
            }else{
                tr[p].t1=0;
                tr[p].t2=1;
            }
            return;
        }
        int mid=(l+r)/2;
        if(mid>=x)modify(p*2,l,mid,x,c);
        else modify(p*2+1,mid+1,r,x,c);
        pushup(p);
    }
    Info query(int p,int l,int r,int L,int R){
        if(l>=L&&r<=R){
            return tr[p];
        }
        int mid=(l+r)/2;
        Info res={0,0,0};
        if(mid>=L)res=query(p*2,l,mid,L,R);
        if(mid<R)res=res+query(p*2+1,mid+1,r,L,R);
        return res;
    }
}T;
struct BIT{
    int tr[N];
    inline int lowbit(int x){
        return x&(-x);
    }
    void add(int x,int k){
        for(int i=x;i<=n;i+=lowbit(i)){
            tr[i]+=k;
        }
    }
    int query(int x){
        if(!x)return 0;
        int res=0;
        for(int i=x;i;i-=lowbit(i)){
            res+=tr[i];
        }
        return res;
    }
}T3;
struct segtree2{
    static struct Info{
        int val,mx;//操作完之后的值、最大值
        int t;//还剩下几次-1没有减
        int val2,mx2;//不考虑chkmax时的值（区间和）、最大值
        int l,r;
        int sb;//这个点的右边 以左边的值进去的最大值
        int id;//节点编号
        int cnt1;
        Info operator + (Info y){
            Info res;
            res.l=l;
            res.r=y.r;
            res.val2=val2+y.val2;
            res.mx2=max(mx2,val2+y.mx2);
            res.val=val+y.val-min(y.t,val);
            res.t=t+(y.t-min(y.t,val));
            int mid=(l+r)/2;
            ////111
            res.sb=calc(y.id,tr[y.id].l,tr[y.id].r,val);
            res.mx=max(mx,res.sb);
            res.cnt1=cnt1+y.cnt1;
            return res;
        }
    }tr[4*N];
    static int calc(int p,int l,int r,int x){
        //计算区间p初始是x 操作完之后的最大值
        //debug(p,l,r);
        if(l==r){
            if(tr[p].t==1){
                return x;
            }else{
                return x+1;
            }
        }
        int mid=(l+r)/2;
        if(x<=tr[p*2].t){
            return max(tr[p].sb,calc(p*2,l,mid,x));////111
        }else{
            return max(tr[p*2].mx2+x,calc(p*2+1,mid+1,r,x+tr[p*2].val2));
        }
    }
    void pushup(int p,int l,int r){
        tr[p]=tr[p*2]+tr[p*2+1];
        tr[p].id=p;
    }
    void build(int p,int l,int r){
        if(l==r){
            tr[p].l=tr[p].r=l;
            tr[p].val=max(0,a[l]);
            tr[p].val2=a[l];
            tr[p].mx=max(0,a[l]);
            tr[p].mx2=max(0,a[l]);
            tr[p].t=(a[l]==-1?1:0);
            tr[p].id=p;
            tr[p].cnt1=(a[l]==1);
            return;
        }
        int mid=(l+r)/2;
        build(p*2,l,mid);
        build(p*2+1,mid+1,r);
        pushup(p,l,r);
        //debug(p,l,r,tr[p].val);
    }
    void modify(int p,int l,int r,int x,int c){
        if(l==r){
            tr[p].val=max(0,c);
            tr[p].val2=c;
            tr[p].mx=max(0,c);
            tr[p].mx2=max(0,c);
            tr[p].t=(c==-1?1:0);
            tr[p].cnt1=(c==1);
            return;
        }
        int mid=(l+r)/2;
        if(mid>=x)modify(p*2,l,mid,x,c);
        else modify(p*2+1,mid+1,r,x,c);
        pushup(p,l,r);
    }
    int find(int p,int l,int r,int L,int R,Info &res,int tcnt){
        //找第一个不合法的位置
        //debug(p,l,r,L,R);
        if(l>=L&&r<=R){
            Info tmp=res+tr[p];
            int cnt=tcnt-tmp.cnt1;
            if(tmp.val+cnt>=tmp.mx){
                res=tmp;
                return -1;
            }
            if(l==r){
                return (tmp.val+cnt>=tmp.mx?l+1:l);
            }
        }
        int mid=(l+r)/2;
        if(mid>=L){
            int t=find(p*2,l,mid,L,R,res,tcnt);
            if(t!=-1)return t;
        }
        if(mid<R){
            return find(p*2+1,mid+1,r,L,R,res,tcnt);
        }
        return -1;
    }
}T2;
segtree2::Info segtree2::tr[4*N];
void solve_(){
    io.read(n),io.read(q);
    for(int i=1;i<=n;i++){
        io.read(a[i]);
        if(a[i]==1)T3.add(i,1);
    }
    T.build(1,1,n);
    T2.build(1,1,n);
    for(int i=1;i<=q;i++){
        int op;
        io.read(op);
        if(op==1){
            int x;
            io.read(x);
            T.modify(1,1,n,x,-a[x]);
            T2.modify(1,1,n,x,-a[x]);
            if(a[x]==1){
                T3.add(x,-1);
            }else{
                T3.add(x,1);
            }
            a[x]=-a[x];
        }else{
            int l,r;
            io.read(l),io.read(r);
            segtree2::Info tmp={0,0,0,0,0,0,0,0,0};
            int tcnt=T3.query(r)-T3.query(l-1);
            int res=T2.find(1,1,n,l,r,tmp,tcnt);
            if(res==-1)res=r;
            else res=res-1;
            //debug(res);
            io.write(T.query(1,1,n,l,res).val+tcnt);
            io.push('\n');
        }
    }
}
signed main(){
    int testcase,multitest=0;
    if(multitest)cin>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```
