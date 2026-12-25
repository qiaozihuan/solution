# 题意
给定一棵树，请你求出每个点会成为多少颗子树的重心。

# 解法
根据简化的题意，我们可以知道，每个点的对答案的贡献其实就是编号乘以当前点为重心的子树数量。编号是已知的，难点在于求以当前点为重心的子树数量。

假设我们现在正在枚举一个点 $x$，设 $si_x$ 表示 $x$ 子树大小，$mx1_x,mx2_x$ 分别表示 $x$ 的最大和次大儿子节点编号。
![](https://cdn.luogu.com.cn/upload/image_hosting/puiurxfw.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

假设枚举到点 $x$ 。

分类讨论一下（钦定 $x$ 表示切开树之后的一个子树的重心）：
1. 假设重心根本不在 $x$ 子树上，那必然就在另一边，假设此重心为 $y$。那么根据树的重心的定义，可以得到：

$$si_{mx1} \leq \frac{n-si_y}{2}$$

化简省略，上式含义为：在切除 $y$ 子树后，显然 $mx1_x$ 不受任何影响，只需要保证还是满足重心性质即可。

2. 假设重心在 $x$ 子树上（此时 $y$ 移到 $mx1_x$ 子树内），那显然就一定要从 $x$ 的重儿子 $mx1_x$ 里面切除一部分，此时去掉那部分切除后，有可能 $mx1_x$ 不再是 $x$ 的最大子树，而有可能是 $mx2_x$。

$$\begin{cases} si_{mx1_x} -si_y \leq \frac{n-si_y}{2} \\ si_{mx2_x} \leq \frac{n-si_y}{2}\end{cases}$$

含义就是要保证 $x$ 的最大的子树也要不超过总子树大小一半，但是不知道是 $mx2_x$ 更大还是 $mx1_x$ 在切掉一部分后的剩余子树更大，因此需要两个同时保证。

最后可以解得：
$$2 \times si_{mx1_x} -n \leq si_y \leq n- 2\times si_{mx2_x}$$

不难发现，相当于就是求这个区间有多少符合的节点数。显然，$si_u$ 大小至多不超过 $n$，考虑使用一个权值树状数组，计算 $si_u=i$ 的点，维护的操作就是简单的单点加，区间求和即可。

如何快速对于每个点都求？考虑使用递归的方式从上往下做，用类似换根的思路，发现 $u,v$ 之间的边如果断掉，原本以 $u$ 为根时有 $si_v$ 和 $n-si_v$ 两部分，断掉后 $u$ 少了 $si_v$，从 $v$ 为根来说相当于多了 $si_v$，并且此时 $u$ 算作 $v$ 的上层子树，因为此时只考虑下层子树，必须先跳过，因此需要减去一个 $n-si_v$，这里刚好可以使用树状数组动态维护。

然而，如果只使用树状数组去维护，你会发现无法区分做贡献的 $si_x$，有哪些是 $v$ 子树内的，哪些是 $u$ 外部的（显然这一部分不可以做贡献）。这里树状数组就有一些误差。

修复的话需要（以情况一为例，情况二同理）减去当前点 $u$ 子树内下层子树贡献，加上上层子树做的贡献。这里需要快速查询一个子树内（等价于在 DFS 序上区间查询）快速求 $si_x$ 在某个区间范围内的数量，可以想到按 DFS 序建主席树，每个位置存入对应节点的 $si$，维护历史版本（DFS序上节点）前缀，这样就可以用差分做到区间查询。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=3e5+10;
namespace fast_IO {
#define IOSIZE 100000
	static unsigned int precision = 6, POW[10] = {1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000};
	static char obuf[IOSIZE], *p3 = obuf;
#ifdef ONLINE_JUDGE
	static char ibuf[IOSIZE], *p1 = ibuf, *p2 = ibuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#endif
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
	inline int64_t read() { int64_t s = 0; int w = 1; char ch; while (ch = getchar(), !(ch>47 and ch<58) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while ((ch>47 and ch<58)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> static inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !(ch>47 and ch<58) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while ((ch>47 and ch<58)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> static inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	static inline bool read(char &s) { while (s = getchar(), isspace(s) and s != EOF); return s != EOF; }
	static inline void print(char x) { putchar(x); }
	static inline bool read(char *s) { char ch; while (ch = getchar(), (ch<33) && ch != EOF); if (ch == EOF) return false; while (!(ch<33) and (ch != EOF)) *s++ = ch, ch = getchar(); *s = '\0'; return true; }
	static inline void print(char *x) { while (*x) putchar(*x++); }
	static inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	static inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), (ch<33) and ch != EOF); if (ch == EOF) return false; while (!(ch<33)) s += ch, ch = getchar(); return true; }
	static inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	static inline bool read(bool &b) { char ch; while(ch=getchar(), (ch<33) and ch != EOF); return ch == EOF ?false :(b=ch^48, true); }
	static inline void print(bool b) { putchar(b+48); }
	static inline bool read(double &x) { char ch = getchar(); int f = 1; for(; (ch<48 or 57<ch) and (ch != EOF); ch=getchar()) if(ch == '-')	f = -1; if(ch == EOF)	return false; for(x=0; 47<ch and ch<58; ch=getchar())	x = x*10 + (ch^48); if(ch != '.')	return x *= f, true; double y = 0.1; for(ch=getchar(); 47<ch and ch<58; ch=getchar())	x += y*(ch^48), y /= 10; return x *= f, true; }
	static inline void print(double x) { if(x < 0) putchar('-'), x = -x; if(!precision) print((unsigned long long)(x-(unsigned long long)(x)>=0.5 ?x+1 :x)); else { unsigned long long xx = x; double y = ((x-xx)*POW[precision]); unsigned long long yy = (y-(unsigned long long)(y)>=0.5 ?y+1 :y); if(yy == POW[precision])	xx++, yy = 0; print(xx), putchar('.'); for(int j=precision-1; ~j; j--)	putchar(48+yy/POW[j]%10); } }
	template<typename T, typename... T1> static inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> static inline void print(T a, T1... other) { print(a), print(other...); }
	static struct Fast_IO {
		bool flag = 1;
		inline ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); }
		inline void SetPrecision(int x) { if(x > 9)	throw runtime_error("Precision too high!"); else if(x < 0) throw runtime_error("Precision too low!"); else precision = x; }
		inline operator bool() { return flag; }
	} io;
	Fast_IO& operator >> (Fast_IO &io, char *b) { return io.flag &= read(b), io; }
	template<typename T> static Fast_IO& operator >> (Fast_IO &io, T &b) { return io.flag &= read(b), io; }
	template<typename T> static Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
int n,si[N],mx[N][2],rt[N],dfn,l1[N],l2[N],r1[N],r2[N],pre[N],suf[N],from[N],fa[N],res=0;
/*
si[x]:x节点子树大小 
mx[x][0]/[1]:x最大，次大下层子树节点编号
rt[x]:DFS序第x个点对应的可持久化线段树版本根节点编号
l1,r1:情况1区间左右端点（x属于分割后的下层子树时，合法子树大小s下限和上限） 
l2,r2:情况2区间左右端点（x属于分割后的上层子树时，合法子树大小s下限和上限）
pre[x],suf[x]：x子树DFS序左右端点
from[x]:DFS序中的x来自节点编号 
*/
vector<int>g[N];
struct fenwick{
	int t[N];
	#define lb(x) (x&(-x))
	void clear(){F(i,1,n)t[i]=0;}
	void add(int l,int k){for(;l<=n;l+=lb(l))t[l]+=k;}
	int ask(int l){
		int res=0;
		for(;l;l-=lb(l))res+=t[l];
		return res;
	}
	int query(int l,int r){return r>=l?ask(r)-ask(l-1):0;}
	#undef lb(x)
}bit;
struct SGT{//通过为所有子树建立一颗主席树，可以通过查询历史版本的方式快速查到子树内si[u]在区间[l,r]的数量 
	int id=0;
	struct node{int l,r,v;}t[N<<5];
	void build(int&p,int l,int r){
		if(!p)p=++id;
		if(l==r)return t[p]={0,0,0},void();
		int mid=(l+r)>>1;
		build(t[p].l,l,mid);build(t[p].r,mid+1,r);
	}
	void update(int&p,int lst,int l,int r,int pos){
		p=++id;
		t[p]=t[lst],t[p].v++;
		if(l==r)return; int mid=(l+r)>>1;
		if(pos<=mid)update(t[p].l,t[lst].l,l,mid,pos);
		else update(t[p].r,t[lst].r,mid+1,r,pos);
	}
	int query(int x,int y,int l,int r,int ql,int qr){
		if(ql>qr||ql>r||qr<l)return 0;
		if(ql<=l&&r<=qr)return t[y].v-t[x].v;
		int mid=(l+r)>>1;
		return query(t[x].l,t[y].l,l,mid,ql,qr)+query(t[x].r,t[y].r,mid+1,r,ql,qr);
	}
}seg;
void dfs1(int u,int fat){
	si[u]=1,pre[u]=++dfn,rt[dfn]=0,from[dfn]=u,fa[u]=fat;
	int mx1=0,mx2=0;
	for(int v:g[u]){
		if(v==fat)continue;
		dfs1(v,u),si[u]+=si[v];
		if(si[mx[u][0]]<si[v])mx[u][1]=mx[u][0],mx[u][0]=v;
		else if(si[mx[u][1]]<si[v])mx[u][1]=v;
	}
	mx1=si[mx[u][0]],mx2=si[mx[u][1]];//这里的mx1,mx2表示的是以u为根时的最大和次大子树大小 
	if(fa[u])bit.add(si[u],1);//根节点没有父节点，无法通过删边的操作使得根节点与其父节点分开从而做贡献，因此不可以将根节点统计进去 
	if(n-si[u]>si[mx[u][0]]){
		mx[u][1]=mx[u][0],mx[u][0]=fa[u];
		mx2=mx1,mx1=n-si[u];
	}else if(n-si[u]>si[mx[u][1]])mx[u][1]=fa[u],mx2=n-si[u];
	l1[u]=max(1ll,2*mx1-n),r1[u]=n-2*mx2; 
	l2[u]=1,r2[u]=n-mx1*2,suf[u]=dfn;
}
void dfs2(int u){
	if(mx[u][0]==fa[u])res+=u*bit.query(l1[u],r1[u]);//若最大子树是父节点，为情况1 
	else res+=u*bit.query(l2[u],r2[u]);//情况2 
	for(int v:g[u]){
		if(v==fa[u])continue;
		bit.add(si[v],-1);
		bit.add(n-si[v],1);
		dfs2(v);
		bit.add(si[v],1);
		bit.add(n-si[v],-1);
	}
}
signed main(){
//	freopen("centroid.in","r",stdin);
//	freopen("centroid.out","w",stdout);
	int T;cin>>T;
	while(T--){
		cin>>n;
		res=dfn=seg.id=0;
		bit.clear();
		F(i,1,n)g[i].clear(),mx[i][0]=mx[i][1]=0,fa[i]=0;
		F(i,2,n){
			int u,v;cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		dfs1(1,0),dfs2(1);
		F(i,1,n)seg.update(rt[i],rt[i-1],1,n,si[from[i]]);
		F(u,1,n){
			if(mx[u][0]!=fa[u]){//情况2 
				int v=mx[u][0]; 
				res-=u*seg.query(rt[pre[v]-1],rt[suf[v]],1,n,l2[u],r2[u]);
				res+=u*seg.query(rt[pre[v]-1],rt[suf[v]],1,n,l1[u],r1[u]);
			}else{//情况1 
				res-=u*seg.query(rt[pre[u]],rt[suf[u]],1,n,l1[u],r1[u]);
				res+=u*seg.query(rt[pre[u]],rt[suf[u]],1,n,l2[u],r2[u]);
			}
		}
		cout<<res<<"\n";
	}
	return 0;
}
```

::::

::::info[补充]
原本不加快读写的代码在 LOJ 上会全 TLE，貌似是常数太大。加了快读写可以 AC（快了非常多），但是在洛谷上优化不明显，有点猎奇。
::::
