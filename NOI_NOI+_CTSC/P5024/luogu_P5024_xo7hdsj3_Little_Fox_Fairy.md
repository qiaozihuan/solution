## [P5024 \[NOIP 2018 提高组\] 保卫王国](https://www.luogu.com.cn/problem/P5024)

动态 DP 多倍经验。

动态 DP 模板题要求的是最大权独立集，这题要求的是最小权覆盖集。

有个结论就是最小权覆盖集等于全集减去最大权独立集。

然后就是一样的了。

必须选和不能选可以转化为改点权。

必须选就改成负无穷大，不能选就改成无穷大，统计答案的时候就把加了的减掉就好了。

所以来讲最大权独立集的做法。

首先这个东西要是没有修改，那么就是那个没有上司的舞会。

$f_{i,0/1}$：第 $i$ 个节点选/不选该节点的最大权值，然后从下到上 DP 即可。

然后发现改点权，会修改的 $f$ 数组的值就是这个点到根节点上面的链的那一串 $f$。

由于树有可能是链，所以要拿个什么玩意来平衡一下。

考虑树链剖分，$f$ 数组的定义不变，再定义一个新的数组 $g$，表示第 $i$ 个节点选/不选该节点的最大权值（不包括重儿子）。

然后想一下如何由 $f_{v,0/1}$ 推到 $f_{u,0/1}$。

可以列出如下方程式：

$$
f_{u,0} = \max (f_{v,0}+g_{u,0},f_{v,1}+g_{u,0})\\
f_{u,1} = \max (f_{v,0}+g_{u,1},-INF)
$$

发现这个东西有结合律，然后拿矩阵快速维护这个东西。

写出矩阵转移式：

$$
\begin{bmatrix} f_{v,0} & f_{v,1} \end{bmatrix} \times \begin{bmatrix} g_{u,0} & g_{u,1} \\ g_{u,0} & -INF \end{bmatrix} = \begin{bmatrix} f_{u,0} & f_{u,1} \end{bmatrix}
$$

重载乘法运算符，丢到线段树上维护。

然后修改的时候，因为 $g$ 数组没有维护重儿子，所以每一次只会修改树剖上面的轻边，也就是最多只会修改 $\log _2 n$ 次。

每一次修改 $\log n$，所以总时间复杂度 $O(n \log ^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
#define grep(i,a,b) for (auto i : a[b]) 
#define max(a,b) Max(a,b)
using namespace std;
namespace fast_IO {
	#define IOSIZE 100000
		char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
	#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
	#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
	#define isdigit(ch) (ch>47&&ch<58)
	#define isspace(ch) (ch<33)
		template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
		template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
		template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
		inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
		inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
		inline void print(char x) { putchar(x); }
		inline void print(char *x) { while (*x) putchar(*x++); }
		inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
		inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
		inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
		inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
		inline void print(bool b) { putchar(b+48); }
		template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
		template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
		struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
		template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
		template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
	#define cout io
	#define cin io
	#define endl '\n'
} using namespace fast_IO;
const int N=2e5+10;
const int INF=1e18;

int n,m,val[N],rt[N];
int fa[N],dep[N],siz[N],son[N],top[N],idx[N],cnt,ed[N],f[N][2],g[N][2];
string q1uple;
vector<int> e[N];
struct Matrix {
	int a[2][2];
}seq[N];
inline int Max(const int &x,const int &y) {return x>y?x:y;}
inline Matrix operator * (const Matrix &x,const Matrix &y) {
	Matrix res;
	res.a[0][0]=max(x.a[0][0]+y.a[0][0],x.a[0][1]+y.a[1][0]);
	res.a[0][1]=max(x.a[0][0]+y.a[0][1],x.a[0][1]+y.a[1][1]);
	res.a[1][0]=max(x.a[1][0]+y.a[0][0],x.a[1][1]+y.a[1][0]);
	res.a[1][1]=max(x.a[1][0]+y.a[0][1],x.a[1][1]+y.a[1][1]);
	return res;
}
namespace SGT {
    struct node {
        int l,r,ls,rs;
        Matrix val;
        #define ls t[u].ls
        #define rs t[u].rs
    }t[N<<2];
    int tim;
    inline void push_up(int u) {
        t[u].val=t[rs].val*t[ls].val;
        return ;
    }
    inline void build(int &u,int l,int r) {
        u=++tim;
        t[u].l=l,t[u].r=r;
        if (l==r) {
            t[u].val=seq[l];
            return ;
        }
        int mid=l+r>>1;
        build(ls,l,mid),build(rs,mid+1,r);
        return push_up(u);
    }
    inline void update(int u,int p) {
        if (t[u].l==t[u].r) {
            t[u].val=seq[t[u].l];
            return ;
        }
        int mid=t[u].l+t[u].r>>1;
        if (p<=mid) update(ls,p);
        else update(rs,p);
        return push_up(u);
    }
    inline Matrix query(int u,int l,int r) {
        if (t[u].l>=l and t[u].r<=r) return t[u].val;
        int mid=t[u].l+t[u].r>>1;
        if (r<=mid) return query(ls,l,r);
        if (l>mid) return query(rs,l,r);
        return query(rs,l,r)*query(ls,l,r);
    }
}using namespace SGT;
inline void build() {
    rep(i,1,n) if (top[i]==i) build(rt[i],idx[i],ed[i]);
    return ;
}
inline void dfs(int u,int fth) {
    fa[u]=fth,siz[u]=1,dep[u]=dep[fth]+1;
    grep(v,e,u) {
        if (v==fth) continue;
        dfs(v,u);
        siz[u]+=siz[v];
        if (siz[v]>siz[son[u]]) son[u]=v;
    }
    return ;
}
inline void df5(int u,int tp) {
    top[u]=tp,idx[u]=++cnt,ed[tp]=max(ed[tp],cnt);
    if (!son[u]) return ;
    df5(son[u],tp);
    grep(v,e,u) {
        if (v==fa[u] or v==son[u]) continue;
        df5(v,v);
    }
    return ;
}
inline void dfz(int u) {
    f[u][1]=g[u][1]=val[u];
    grep(v,e,u) {
        if (v==fa[u]) continue;
        dfz(v);
        f[u][0]+=max(f[v][0],f[v][1]);
        f[u][1]+=f[v][0];
        if (v==son[u]) continue;
        g[u][0]+=max(f[v][0],f[v][1]);
        g[u][1]+=f[v][0];
    }
    seq[idx[u]]={g[u][0],g[u][1],g[u][0],-INF};
    return ;
}
inline void modify(int u,int w) {
    seq[idx[u]].a[0][1]+=w-val[u];val[u]=w;
    while (u) {
        Matrix pre=t[rt[top[u]]].val;
        update(rt[top[u]],idx[u]);
        Matrix nex=t[rt[top[u]]].val;
        u=fa[top[u]];
        seq[idx[u]].a[1][0]=seq[idx[u]].a[0][0]+=max(nex.a[0][0],nex.a[0][1])-max(pre.a[0][0],pre.a[0][1]);
        seq[idx[u]].a[0][1]+=nex.a[0][0]-pre.a[0][0];
    }
    return ;
}
inline int query() {
    Matrix res=t[rt[1]].val;
    return max(res.a[0][0],res.a[0][1]);
}
signed main() {
	cin>>n>>m;cin>>q1uple;
	int sum=0;
    rep(i,1,n) cin>>val[i],sum+=val[i];
	rep(i,1,n-1) {
		int u,v;cin>>u>>v;
		e[u].eb(v),e[v].eb(u);
	}
	dfs(1,0),df5(1,1),dfz(1),build();
	while (m--) {
		int x,op1,y,op2;
		cin>>x>>op1>>y>>op2;
		if ((fa[x]==y or fa[y]==x) and !op1 and !op2) {
			cout<<-1<<endl;
			continue;
		}
		int u=val[x],v=val[y];
		modify(x,u+(op1?-INF:INF));
		modify(y,v+(op2?-INF:INF));
		// cout<<val[x]<<" "<<val[y]<<endl;
		int res=(sum-query()+(op1?0:INF)+(op2?0:INF));
		cout<<res<<endl;
		modify(x,u);
		modify(y,v);
	}
	return (0-0);
}
```
