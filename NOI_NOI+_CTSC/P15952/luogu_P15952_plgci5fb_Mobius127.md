题意简化：三种操作，移除/放回一个点；指定 $x$ 和其所在连通块的点 $y$，点权 $ans_y+(-1)^{\operatorname{dist}(x, y)}\alpha$，每次 3 操作顺带查询连通块点的个数。所有操作结束后计算所有点的点权和。

记 $x\oplus y$ 表示 $x, y$ 处于同一个连通块，$dis_x$ 表示 $x$ 的深度（到根 1 的距离）

设
$$
ans_x=(-1)^{dis_x}f_{x}=\sum_{x \oplus opr_i } \alpha_i (-1)^{\operatorname{dist}(x, opr_i)}
$$
通过二分可以找到 $opr_i$ 所在联通块深度最浅的点 $u$，我们可以通过深度奇偶性将一次 3 操作 $opr_i, \ \alpha$ 等价于 $u, \ (-1)^{dis_{opr_i}-dis_u}\alpha$，记 $T_x$ 为子树集合，

于是距离可以直接用深度相减
$$
(-1)^{dis_x}f_x=\sum_{x \in T_{u_i} } (-1)^{dis_{opr_i}-dis_u}\alpha (-1)^{dis_x-dis_{u}}
$$
即
$$
f_{x}=\sum_{x \in T_{u_i} } (-1)^{dis_{opr_i}}\alpha
$$
这样子消掉了奇偶性的影响，考虑维护 $f_{i}$

$u$ 向下走，会在不同方向上遇到第一个被取出的点 $v_j$，那么一次 3 操作实际影响到的点为：
$$
siz_x=T_{x}-\bigcup T_{v_j}
$$
一个比较直接的方式是在 $v_j$ 被放回时把 $x$ 对 $T_{v_j}$ 的贡献消除，考虑同一链上的已移除的点可能会重复算贡献

$(x, y, w)$ 其中 $x$ 为操作点，$y\in T_x, w\in T_y$ 且 $y, w$ 都被移除了：

- 如果 $y$ 先放回，那么 $x$ 产生的贡献在 $T_y$ 中被消除，$w$ 处记录的贡献也被消除
- 如果 $w$ 先放回，那我们就必须要考虑把 $x$ 在 $T_y$ 的贡献先加回来（与 $T_w$ 重叠部分），那么在 $y$ 被放回时就可以直接消除了。
- 更一般的，若路径是 $(x, v_1, v_2, \dots v_k)$，我们再放回 $v_i$ 时，只需要考虑把 $v_{i-1}$ 的贡献加回来即可

接下来考虑同样的方法数连通块点个数  $siz_x$，当某个 $v_j$ 被删除/还原时，它影响到的 $siz$ 即为 $v_j$ 向上走碰到第一个被删除的点 $v_{j-1}$ 之前的所有点，通过二分找 $v_{j-1}$ 变为树上路径加。

同理这里也会有先后删导致的贡献重复问题，找 $v_{j-2}$ 把贡献提前计算即可。

整理完所有操作发现全都为树上路径/子树加+查询单点值操作，于是使用 树剖+树状数组 即可 $O(n\log^2 n)$ 解决。

```cpp
#include <bits/stdc++.h>
#define vi vector<int>
#define pb push_back
#define mp make_pair
#define st first
#define nd second
using namespace std;
typedef long long ll;
typedef pair <int, int> Pii;
const int INF=0x3f3f3f3f;
const int cp=998244353;
inline int mod(int x){return x+(x<0?cp:0)-(x>=cp?cp:0);}
inline void plust(int &x, int y){x=mod(x+y);return ;}
inline void minut(int &x, int y){x=mod(x-y);return ;}
inline int read(){
	char ch=getchar();int x=0, f=1;
	while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
inline void write(int x){
    if(x<0) putchar('-'), x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
inline int ksm(int a, int b=cp-2){
	int ret=1;
	for(; b; b>>=1, a=1ll*a*a%cp)
		if(b&1) ret=1ll*ret*a%cp;
	return ret;
}
const int N=1e5+5;
int n, Q;vi G[N];
int dep[N], fa[N], siz[N], son[N], top[N], dfn[N], bac[N];
void dfs(int x){
	siz[x]=1;
	for(auto v:G[x]) if(!dep[v]){
		dep[v]=dep[x]+1;fa[v]=x;
		dfs(v);siz[x]+=siz[v];
		if(siz[son[x]]<siz[v]) son[x]=v;
	}
}
void dfsg(int x, int p){
	top[x]=p;dfn[x]=++dfn[0];bac[dfn[0]]=x;
	if(son[x]) dfsg(son[x], p);
	for(auto v:G[x]) if(!top[v]) dfsg(v, v);
}

template<typename T>
class Fenwick{
private:
    int n;
    vector<T> bit;
public:
    Fenwick(int n=0){init(n);}
    void init(int n_) {n=n_;bit.assign(n+1, T(0));}
    void add(int x, T v){for(; x<=n; x+=x&-x) bit[x]+=v;}
    T sum(int x) const{T res=0;for(; x; x-=x&-x) res+=bit[x];return res;}
    void range_add(int l, int r, T val){
    	if(l>r) return;add(l, val);
        if(r+1<=n) add(r+1, -val);
    }
    void seti(int x, T v){range_add(x, x, v);}
    T qry(int x) const{return sum(x);}
};
Fenwick <int> sz, f;

set <Pii> S[N];
bool vis[N];
int lst[N];
int findpre(int x){//查询 x 向上最多走到哪
	if(vis[fa[x]]||x==1) return x;
	int res=x;
	while(x){
		int y=top[x];
		auto it=S[y].upper_bound({dep[x], x});
		if(it==S[y].begin()) res=y, x=fa[y];
		else{
			--it;if(it->nd!=x) res=son[it->nd];
			break;
		}
	}
	return res;
}
void upd(int x, int v){for(; x; x=fa[top[x]]) sz.range_add(dfn[top[x]], dfn[x], v);}
void mdy(int op, int x){
	if(op>0) vis[x]=0, S[top[x]].erase({dep[x], x});
	int y=findpre(x), z=fa[y], val=siz[x]-sz.qry(dfn[x]);
	bool flg=z&&vis[z];
	upd(fa[x], -op*val);if(flg) upd(fa[z], op*val);
	
	if(op<0){
		S[top[x]].insert({dep[x], x});
		vis[x]=1;
		lst[x]=f.qry(dfn[x]);	
		if(flg) lst[x]-=f.qry(dfn[z])-lst[z];
	} 
	else{
		int nw=f.qry(dfn[x]);
		f.range_add(dfn[x], dfn[x]+siz[x]-1, lst[x]-nw);
		if(flg){
			nw=f.qry(dfn[z]);
			f.range_add(dfn[x], dfn[x]+siz[x]-1, nw-lst[z]);
		}
	}
}
signed main(){
	n=read();
	sz.init(n);
	f.init(n);
	for(int i=1, u, v; i<n; ++i)
		u=read(), v=read(),
		G[u].pb(v), G[v].pb(u);
	dfs(dep[1]=1);
	dfsg(1, 1);
	Q=read();
	for(int i=1; i<=Q; ++i){
		int op=read(), x=read(), a;
		if(op<=2) mdy((op&1)?-1:1, x);
		else{
			a=read();
			int y=findpre(x);
			int Tsize=siz[y]-sz.qry(dfn[y]);
			f.range_add(dfn[y], dfn[y]+siz[y]-1, a*((dep[x]&1)?-1:1));
			printf("%d\n", Tsize*a);
		}
	}
	for(int i=1; i<=n; ++i) if(vis[i]) mdy(1, i);
	int ans=0;
	for(int i=1; i<=n; ++i){
		int delta=f.qry(dfn[i])*((dep[i]&1)?-1:1);
		delta=(delta%360+360)%360;
		ans+=delta;
		// printf("%d ", delta);
	}
	printf("%d\n", ans);
	return 0;
}
```
