场上首 A，给个 $\mathcal{O}(n\log^2n)$ 的题解。

观察操作，可以发现白色一定一直是一个连通块，也就是说，白点是哪一个不影响答案。

求执行操作次数的期望，根据期望的**线性性**，原问题可以变成每个蓝点被选中的概率和。这里和 [ARC114E](https://www.luogu.com.cn/problem/AT_arc114_e) 是一样的。

考虑计算一个蓝点的概率：把原本给定的一条链当作根，那么每个蓝点被选中，他的子树内**第一个**被选中的就应该是它本身。因此，这个蓝点被选中的概率就是**该点权值除以子树带权和**。

把原本的一条链放在以 $1$ 号点为根的树上看所有点的贡献，这样才好处理多次询问：

发现只有 $\text{LCA}$ **祖先链**上的点的贡献不一样与一开始**给定链**上的点贡献为 $0$。其他的点贡献都是以 $1$ 号点为根的贡献。

$\text{LCA}$ 祖先链的点贡献：该点权值除以所有点权值和减 **$\text{LCA}$ 所在儿子**子树的权值和。如图，其中红色节点表计算的点，蓝色子树表示要减去的权值：

![](https://cdn.luogu.com.cn/upload/image_hosting/h6evkjwn.png)

把所有贡献都讨论清楚后，就可以用数据结构优化了。

直接上**重链剖分**。每个点先**维护以 $1$ 号点为根**的贡献，接着用**所有点**贡献减**给定链**上和 $\text{LCA}$ **祖先链**贡献即可算出大部分点的贡献。

为了算出祖先链上贡献，每个点再维护**所有点权值和减重儿子带权和**。这样，可以算出大部分祖先链上点的答案。

但下图的红色节点答案需要特殊计算，由于跳重链只会跳 $\log n$ 次，所以暴力计算即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/2b8zquji.png)

考虑修改操作，这个修改操作的性质很好，是交换一条边的两点权值，所以只会影响**这两个点**的贡献，直接交换后重新计算答案即可。

由于正解不是 $\mathcal{O}(n\log^2n)$ 的，如果被卡常了，重剖用树状数组维护，加快读，不要用 $\text{long long}$ 存答案，加了这些就能过了。

场上代码：

```cpp
#include <bits/stdc++.h>
// #define int long long
#define maxm 500005
#define maxn 1005
#define inf 0x3f3f3f3f3f3f
#define mod 1000000007
#define msk cerr
using namespace std;
namespace fast_IO {
#define IOSIZE 100000
	static unsigned int precision = 6, POW[10] = {1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000};	// 向下取整到小数点后第 precision 位
	static char obuf[IOSIZE], *p3 = obuf;
#ifdef ONLINE_JUDGE
	static char ibuf[IOSIZE], *p1 = ibuf, *p2 = ibuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#endif 
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> static inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> static inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> static inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	static inline bool read(char &s) { while (s = getchar(), isspace(s) and s != EOF); return s != EOF; }
	static inline void print(char x) { putchar(x); }
	static inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch) && ch != EOF); if (ch == EOF) return false; while (!isspace(ch) and (ch != EOF)) *s++ = ch, ch = getchar(); *s = '\0'; return true; }
	static inline void print(char *x) { while (*x) putchar(*x++); }
	static inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	static inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch) and ch != EOF); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	static inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	static inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch) and ch != EOF); return ch == EOF ?false :(b=ch^48, true); }
	static inline void print(bool b) { putchar(b+48); }
	static inline bool read(double &x) { char ch = getchar(); int f = 1; for(; (ch<48 or 57<ch) and (ch != EOF); ch=getchar()) if(ch == '-')	f = -1; if(ch == EOF)	return false; for(x=0; 47<ch and ch<58; ch=getchar())	x = x*10 + (ch^48); if(ch != '.')	return x *= f, true; double y = 0.1; for(ch=getchar(); 47<ch and ch<58; ch=getchar())	x += y*(ch^48), y /= 10; return x *= f, true; }
	static inline void print(double x) { if(x < 0) putchar('-'), x = -x; if(!precision) print((unsigned long long)(x-(unsigned long long)(x)>=0.5 ?x+1 :x)); else { unsigned long long xx = x; double y = ((x-xx)*POW[precision]); unsigned long long yy = (y-(unsigned long long)(y)>=0.5 ?y+1 :y); if(yy == POW[precision])	xx++, yy = 0; print(xx), putchar('.'); for(int j=precision-1; ~j; j--)	putchar(48+yy/POW[j]%10); } }
	template<typename T, typename... T1> static inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> static inline void print(T a, T1... other) { print(a), print(other...); }
	static struct Fast_IO { 
		bool flag = 1;
		inline ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } 
		inline void SetPrecision(int x) { if(x > 9)	throw runtime_error("Precision too high!"); else if(x < 0) throw runtime_error("Precision too low!"); else precision = x; } // 浮点数精度设为 x，即精确到小数点后 x 位。
		inline operator bool() { return flag; }
	} io;
	template<typename T> static Fast_IO& operator >> (Fast_IO &io, T &b) { return io.flag &= read(b), io; }
	template<typename T> static Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
int T,n,m,ans;
int a[maxm];
int qpow(int x,int y){
    int sum=1;x%=mod;
    while(y){
        if(y&1)sum=1ll*sum*x%mod;
        y>>=1;x=1ll*x*x%mod;
    }return sum;
}
#define Inv(x) qpow(x,mod-2)
struct node{int x,y;}o[maxm];
struct edge{int to,nxt;}e[maxm<<1];
int h[maxm],star;
void add(int x,int y){e[++star]=(edge){y,h[x]};h[x]=star;}
int fa[maxm],sz[maxm],son[maxm],dep[maxm],siz[maxm];
struct ykn{
    int t[maxm];
    void add(int x,int y){
        for(;x<=n;x+=x&-x)t[x]=(t[x]+y)%mod;
    }
    int ask(int x){
        int sum=0;
        for(;x;x-=x&-x)sum=(sum+t[x])%mod;
        return sum;
    }
    void Add(int k,int x,int y){
        y=(0ll+y-(0ll+ask(x)-ask(x-1))+mod)%mod;
        add(x,y);
    }
    int Ask(int k,int l,int r){
        return (ask(r)-ask(l-1)+mod)%mod;
    }
}t1,t2;
void Dfs1(int x,int fath){
    fa[x]=fath;dep[x]=dep[fath]+1;sz[x]=1;
    for(int i=h[x];i;i=e[i].nxt){
        int y=e[i].to;
        if(y==fath)continue;
        Dfs1(y,x);sz[x]+=sz[y];
        if(sz[y]>sz[son[x]])son[x]=y;
        siz[x]+=siz[y];
    }
    siz[x]+=a[x];
}
int st[20][maxm],dfn[maxm],l[maxm],r[maxm],tp[maxm],cnt;
void Dfs2(int x,int top){
    st[0][++cnt]=fa[x];dfn[x]=l[x]=cnt;
    tp[x]=top;
    t1.Add(1,dfn[x],1ll*a[x]*Inv(siz[x])%mod);//msk<<"t1:"<<x<<":"<<a[x]*Inv(siz[x])%mod<<"\n";
    t2.Add(1,dfn[x],1ll*a[x]*Inv(siz[1]-siz[son[x]]+mod)%mod);//msk<<"t2:"<<x<<":"<<a[x]*Inv(fsz[x])%mod<<"\n";
    if(son[x])Dfs2(son[x],top);
    for(int i=h[x];i;i=e[i].nxt){
        int y=e[i].to;
        if(y==son[x]||y==fa[x])continue;
        Dfs2(y,y);
    }r[x]=cnt;
}
int CMP(int x,int y){return dfn[x]<dfn[y]?x:y;}
int LCA(int x,int y){
    if(x==y)return x;
    x=dfn[x];y=dfn[y];
    if(x>y)swap(x,y);
    int k=__lg(y-x++);
    return CMP(st[k][x],st[k][y-(1<<k)+1]);
}
int Ask1(int x,int y){//(x,y)子树答案
    if(!x)return 0;
	int fx=tp[x],fy=tp[y],sum=0;
	while(fx^fy){
		if(dep[fx]<dep[fy])swap(x,y),swap(fx,fy);
        sum=(sum+t1.Ask(1,dfn[fx],dfn[x]))%mod;
		x=fa[fx];fx=tp[x];
	}
	if(l[x]>l[y])swap(x,y);
    sum=(sum+t1.Ask(1,dfn[x],dfn[y]))%mod;
    return sum;
}
int Ask2(int x){//(x,y)父亲方向答案
    int fx=tp[x],sum=0,p=0;
    while(x){
        if(fx^x)sum=(sum+t2.Ask(1,dfn[fx],dfn[x]-1))%mod;
        if(p)sum=(sum+1ll*a[x]*Inv(siz[1]-siz[p]))%mod;
        p=fx;x=fa[fx];fx=tp[x];
    }
    return sum;
}
void cg(int x,int y){
    if(y==fa[x])swap(x,y);
    siz[y]=(0ll+siz[y]+a[x]-a[y]+mod)%mod;
    swap(a[x],a[y]);
    t1.Add(1,dfn[x],1ll*a[x]*Inv(siz[x])%mod);
    t2.Add(1,dfn[x],1ll*a[x]*Inv(siz[1]-siz[son[x]]+mod)%mod);
    t1.Add(1,dfn[y],1ll*a[y]*Inv(siz[y])%mod);
    t2.Add(1,dfn[y],1ll*a[y]*Inv(siz[1]-siz[son[y]]+mod)%mod);
}
signed main(){
    // freopen("in.in","r",stdin);
    // freopen("wrong.out","w",stdout);
    // ios::sync_with_stdio(0);
    // cin.tie(0); cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<n;i++){
        cin>>o[i].x>>o[i].y;
        add(o[i].x,o[i].y);add(o[i].y,o[i].x);
    }
    Dfs1(1,0);Dfs2(1,1);
    for(int j=1;j<=19;j++)for(int i=1;i+(1<<j)-1<=n;i++)
        st[j][i]=CMP(st[j-1][i],st[j-1][i+(1<<j-1)]);
    while(m--){
        int op,x,y;cin>>op>>x;
        if(op==1)cg(o[x].x,o[x].y);
        else{
            cin>>y;
            int lca=LCA(x,y),xx=x,yy=y;
            ans=(0ll+t1.Ask(1,1,n)-Ask1(x,y)-Ask1(fa[lca],1)+2*mod)%mod;
            ans=(ans+Ask2(lca))%mod;
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```
