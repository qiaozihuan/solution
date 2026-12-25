首先用 bitset 处理出 $R(x)$ 表示 $x$ 能到的点集合

设 $A(k)=\{i : a_i \leq k\}$，$B(k)=\{i : b_i \geq k\}$

那么对于一次询问 $x,l,r$ 我们设 $S=R(x) \cap (A(r)-A(l-1))$

维护 $A(i)$ 可以分块维护，也就是维护 $A(X),A(2X),A(3X),A(4X)\dots$，这个地方阈值随便取一个基本都行，因为这里主要是防止空间超过 $2048\text{MB}$，我取的是 $X=\frac{n}{256}$

接下来我们可以二分答案，也就是二分一个 $mid$ 看下 $S$ 和 $B(mid)$ 是否有交

类似的维护 $B(n-X),B(n-2X),B(n-3X),B(n-4X)\dots$

需要注意的是这里二分的 $\log$ 是和块的数量有关的

我取的 $X=\frac{n}{16}$，分析一下复杂度为 $O(\frac{nm+nq \log \omega}{\omega})$

中间修了点东西，所以代码写得有点唐，见谅

下面这份代码通过了云斗的数据

```cpp
//Mashiro
#include<bits/stdc++.h>

#define vc vector
#define db double
#define fi first
#define se second
#define ll long long
#define mk make_pair
#define pb push_back
#define RI register int
#define PI pair<int,int>
#define ull unsigned long long
#define err cerr << "   -_-   " << endl
#define debug cerr << " ------------------- " << endl

#define input(x) freopen(#x".in","r",stdin)
#define output(x) freopen(#x".out","w",stdout)

#define NO puts("No")
#define YES puts("Yes")

//#define OccDreamer
//#define int long long

using namespace std;

namespace IO{
	inline ll read(){
		ll X=0, W=0; char ch=getchar();
		while(!isdigit(ch)) W|=ch=='-', ch=getchar();
		while(isdigit(ch)) X=(X<<1)+(X<<3)+(ch^48), ch=getchar();
		return W?-X:X;
	}
	inline void write(ll x){
		if(x<0) x=-x, putchar('-');
		if(x>9) write(x/10);
		putchar(x%10+'0');
	}
	inline void sprint(ll x){write(x), putchar(32);}
	inline void eprint(ll x){write(x), putchar(10);}
}using namespace IO;

const int MAXN = 1e5 + 2;

int c, T;
int n, m, q;
int o[MAXN], x[MAXN], l[MAXN], r[MAXN];
int a[MAXN], b[MAXN], va[MAXN], vb[MAXN];

bitset<100001> arr[MAXN];
bitset<100001> ans, res, tmp; 

vc<int> G[MAXN];

struct Data{
    int B, bel[MAXN], R[MAXN];
    bitset<100001> arr[500];
    inline void clear(){
        for(int i=0;i<500;++i) arr[i].reset();
        return ;
    }
    inline void add(int x, int v){
        for(int i=bel[x];i<=bel[n];++i) arr[i][v]=1;
        return ;
    }
    inline void del(int x, int v){
        for(int i=bel[x];i<=bel[n];++i) arr[i][v]=0;
        return ;
    }
    inline void queryA(int l, int r){
        // [1,r] ^ [1,l-1] res
        if(l==1) tmp.reset();
        else{
            l--;
            tmp=arr[bel[l]-1];
            for(int i=R[bel[l]-1]+1;i<=l;++i) tmp[a[i]]=1;
        }
        res=arr[bel[r]-1];
        for(int i=R[bel[r]-1]+1;i<=r;++i) res[a[i]]=1;
        res^=tmp;
        return ;
    }
    inline int Ask(){
        if(ans.any()==0) return n+1;
        int l=1, r=bel[n], mid;
        while(l<=r){
            mid=(l+r)>>1;
            if((arr[mid]&ans).any()) r=mid-1;
            else l=mid+1;
        }
        // cerr << "l=" << l << ' ' << R[l-1]+1 << ' ' << R[l] << endl;
        // for(int i=1;i<=n;++i) cout << arr[1][i];
        // cout << endl;
        for(int i=R[l-1]+1;i<=R[l];++i)
            if(ans[b[i]]) return i;
        return n+1;
    }
}aa, bb;

inline void solve(){
    n=read(), m=read(), q=read();
    for(int i=1;i<=n;++i) G[i].clear();
    for(int i=1;i<=m;++i){
        int x, y;
        x=read(), y=read();
        G[x].pb(y);
    }
    for(int i=1;i<=n;++i) va[i]=read(), a[va[i]]=i;
    for(int i=1;i<=n;++i) vb[i]=n-read()+1, b[vb[i]]=i;
    for(int i=1;i<=n;++i) arr[i].reset(), arr[i][i]=1;
    for(int i=n;i>=1;--i)
        for(auto j:G[i]) arr[i]|=arr[j];
    for(int i=1;i<=q;++i){
        o[i]=read(), x[i]=read();
        if(o[i]!=3) l[i]=read();
        else l[i]=read(), r[i]=read();
    }
    // return ;
    aa.B=100000/256;
    for(int i=1;i<=n;++i) aa.bel[i]=(i-1)/aa.B+1, aa.R[aa.bel[i]]=i;
    for(int i=1;i<=n;++i){
        if(aa.R[aa.bel[i]]==i){
            aa.arr[aa.bel[i]].reset();
            for(int j=1;j<=i;++j) aa.arr[aa.bel[i]][a[j]]=1;
        }
    }
    bb.B=100000/16;
    for(int i=1;i<=n;++i) bb.bel[i]=(i-1)/bb.B+1, bb.R[bb.bel[i]]=i;
    for(int i=1;i<=n;++i){
        if(bb.R[bb.bel[i]]==i){
            bb.arr[bb.bel[i]].reset();
            for(int j=1;j<=i;++j) bb.arr[bb.bel[i]][b[j]]=1;
        }
    }
    for(int i=1;i<=q;++i){
        if(o[i]==1){
            int A=x[i], B=l[i];
            aa.del(va[A],A); aa.del(va[B],B);
            aa.add(va[A],B); aa.add(va[B],A);
            a[va[A]]=B; a[va[B]]=A;
            swap(va[A],va[B]);
        }
        if(o[i]==2){
            int A=x[i], B=l[i];
            bb.del(vb[A],A); bb.del(vb[B],B);
            bb.add(vb[A],B); bb.add(vb[B],A);
            b[vb[A]]=B; b[vb[B]]=A;
            swap(vb[A],vb[B]);
        }
        if(o[i]==3){
            ans=arr[x[i]];
            aa.queryA(l[i],r[i]);
            // for(int j=1;j<=n;++j) cout << ans[j];
            // cout << endl;
            // debug;
            ans&=res;
            // cerr << "ans=" << endl;
            eprint(n-bb.Ask()+1);
        }
    }
}

int main(){
    freopen("recall.in","r",stdin);
    freopen("recall.out","w",stdout);
    c=read(), T=read();
    while(T--) solve();
    return 0;
}
```
