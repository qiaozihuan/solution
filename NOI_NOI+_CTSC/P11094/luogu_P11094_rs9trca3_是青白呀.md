比较有思维量的数据结构题。

对于这一类区间操作统计合法点数的问题，不妨考虑对点计数而非模拟过程。不妨求出 $L_i$ 表示 $i$ 向左倒下，需要询问的 $l$ 的最大值；$R_i$ 表示 $i$ 向右倒下，需要询问的 $r$ 的最小值。

考虑 $L$ 的求法。考虑由从左到右求 $L$，每个位置由近及远砍树：维护变量 $j$ 表示当前考察的需要砍掉的数的下标。显然有   $a_i-h_i<a_j$。考虑若 $a_j+h_j\leq a_i$，由于其右侧所有树均已经被砍倒，可以令其往右倒下，接着考虑 $j-1$；否则砍倒 $j$ 需要 $L_j$ 及右侧的全部被砍倒，直接考虑 $L_j-1$。由于 $L$ 数组有包含关系，我们显然只需要考虑 $(a_i-h_i,a_i)$ 区间内所有满足 $a_j+h_j> a_i$ 的点中 $L$ 的最小值，并将其与原始范围取 $\min$。第二个条件可以通过把点挂在 $a_j+h_j$ 处消去，于是使用线段树维护单点修改区间最小值即可。$R$ 的求法是类似的。

当我们求得 $L,R$ 之后，对于每一个询问 $l,r$，一个合法的 $i$ 需要满足 $l\leq L_i\leq i\leq r$ 或 $l\leq i\leq R_i\leq r$。考虑一个容斥，我们分别求出有多少个小于等于 $r$ 的 $i$ 满足 $L_i\geq l$；有多少个 $\geq l$ 的 $i$ 满足 $R_i\leq r$；有多少个小于等于 $r$ 的 $R_i$ 满足 $L_i\geq l$。分别离线下来用树状数组维护即可。

细节较多，总复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define double long double
#define qingbai 666
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=5e5+5,M=5e5+5,S=(1<<15)+5,inf=(ll)1e18+7,mo=1e9+7;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m,a[N],h[N];
pii yq[N];
struct query{
    int vl,vr,id,op;
};
struct fenwick{
    int t[N];
    void init(){
        rep(i,1,n)
            t[i]=0;
    }
    void add(int x,int v){
        if(!x)return;
        for(int i=x;i<=n;i+=lowbit(i))
            t[i]+=v;
    }
    int query(int x){
        int res=0;
        for(int i=x;i;i-=lowbit(i))
            res+=t[i];
        return res;
    }
}BIT;
int nop=0;
struct seg{
    int t[4*N];
    void pushup(int x){
        if(!nop)t[x]=min(t[ls(x)],t[rs(x)]);
        else t[x]=max(t[ls(x)],t[rs(x)]);
    }
    void build(int x,int le,int ri){
        t[x]=(nop?0:inf);
        if(le==ri)return;
        int mid=(le+ri)>>1;
        build(ls(x),le,mid),build(rs(x),mid+1,ri);
    }
    void modify(int x,int le,int ri,int p,int v){
        if(le==ri){
            t[x]=v;
            return;
        }
        int mid=(le+ri)>>1;
        if(p<=mid)modify(ls(x),le,mid,p,v);
        else modify(rs(x),mid+1,ri,p,v);
        pushup(x);
    }
    int query(int x,int le,int ri,int ql,int qr){
        if(ql>qr)return nop?0:inf;
        if(ql<=le&&qr>=ri)return t[x];
        int mid=(le+ri)>>1,res=nop?0:inf;
        if(!nop){
            if(ql<=mid)res=min(res,query(ls(x),le,mid,ql,qr));
            if(qr>mid)res=min(res,query(rs(x),mid+1,ri,ql,qr));
        }
        else{
            if(ql<=mid)res=max(res,query(ls(x),le,mid,ql,qr));
            if(qr>mid)res=max(res,query(rs(x),mid+1,ri,ql,qr));
        }
        return res;
    }
}T;
int lp[N],rp[N],ln[N],rn[N];
vector<int>rr[N];
vector<int>delp[N];
vector<query>q[N];
int ans[N];
signed main(){
    read(n),read(m);
    rep(i,1,n)
        read(a[i]),read(h[i]);
    rep(i,1,m)
        read(yq[i].fir),read(yq[i].sec);
    rep(i,1,n){
        if(a[i]-h[i]<a[1])lp[i]=0;
        else lp[i]=upper_bound(a+1,a+n+1,a[i]-h[i])-a;
        if(a[i]+h[i]>a[n])rp[i]=n+1;
        else rp[i]=lower_bound(a+1,a+n+1,a[i]+h[i])-a-1;
    }
    //count the L and R.
    T.build(1,1,n);
    rep(i,1,n){
        ln[i]=min(lp[i],T.query(1,1,n,lp[i],i));
        T.modify(1,1,n,i,ln[i]),delp[rp[i]].push_back(i);
        for(auto j:delp[i])
            T.modify(1,1,n,j,inf);
        delp[i].clear();
    }
    nop=1,T.build(1,1,n);
    repp(i,n,1){
        rn[i]=max(rp[i],T.query(1,1,n,i,rp[i]));
        T.modify(1,1,n,i,rn[i]),delp[lp[i]].push_back(i);
        for(auto j:delp[i])
            T.modify(1,1,n,j,0);
        delp[i].clear();
    }
    //deal with the queries.
    rep(i,1,n)
        rr[ln[i]].push_back(rn[i]);
    //l<=L<=i<=r
    rep(i,1,m)
        q[yq[i].sec].push_back((query){yq[i].fir,n,i,1});
    rep(i,1,n){
        BIT.add(ln[i],1);
        for(auto j:q[i])
            ans[j.id]+=j.op*(BIT.query(j.vr)-BIT.query(j.vl-1));
        q[i].clear();
    }
    //l<=i<=R<=r
    BIT.init();
    rep(i,1,m)
        q[yq[i].fir].push_back((query){1,yq[i].sec,i,1});
    repp(i,n,1){
        BIT.add(rn[i],1);
        for(auto j:q[i])
            ans[j.id]+=j.op*(BIT.query(j.vr)-BIT.query(j.vl-1));
        q[i].clear();
    }
    //l<=L<=R<=r
    BIT.init();
    rep(i,1,m)
        q[yq[i].fir].push_back((query){1,yq[i].sec,i,-1});
    repp(i,n,1){
        for(auto j:rr[i])
            BIT.add(j,1);
        for(auto j:q[i])
            ans[j.id]+=j.op*(BIT.query(j.vr)-BIT.query(j.vl-1));
    }
    rep(i,1,m)
        printf("%lld\n",ans[i]);
    return 0;
}
```
