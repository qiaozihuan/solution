# Solution

毕竟是 lxl 题，考虑二维数点。我们先建立出 DFS 序，设为 $dfn_u$。然后符合条件的实数对 $(v,t)$ 要满足：

- $dfn_u \le dfn_v \le dfn_u + sze_u -1$。
- $dep_v \le dep_u + d$。
- $t+dep_v \le d + dep_u$。

然后考虑 $t$ 的个数是 $1+d+dep_u-dep_v$。把 $(dfn_u,dep_u)$ 描在二维平面内。然后我们只需要记录某个矩形内点的个数和与 $dep_v$ 的和。

不过有一种可能，就是 $v$ 子树内最深节点深度 $mx_v \le dep_u+d$。
这时候它实际上只能到 $mx_v-dep_v+1$ 种数，要减掉多余的，也就是 $d+dep_u-mx_v$。然后很显然，这时候必定有 $dep_v \le dep_u+d$，这样就可以少一个维度。然后还是一样的操作进行二维数点即可。

全用树状数组，你能卡我常？？？

哈哈还真的被卡了。始终在 1.10s 的边缘徘徊。最后通过减少 `for` 循环和加一堆 `inline` 卡过了。

还是借鉴了 Reunite 的快读。这是我手上唯一一份高级快读板子。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,m,tot,dfn[MAXN],sze[MAXN],mx[MAXN],dep[MAXN];
int w[MAXN],d[MAXN]; ll ans[MAXN];
int cnt[MAXN]; ll val[MAXN];
struct Edge {int to,nxt;}edge[MAXN];
int hd[MAXN],Tot;
inline void add_edge(int u,int v) {
	edge[++Tot]={v,hd[u]},hd[u]=Tot;
	return ;	
}
int uval[MAXN],unxt[MAXN],uhd[MAXN],utot;
int qnxt[MAXN],qval[MAXN],qhd[MAXN],qtot;
inline void add_u(int pos,int id) {
	uval[++utot]=id,unxt[utot]=uhd[pos],uhd[pos]=utot;
	return ;
}
inline void add_q(int pos,int id) {
	qval[++qtot]=id,qnxt[qtot]=qhd[pos],qhd[pos]=qtot;
	return ;
}
void dfs(const int u) {
	dfn[u]=++tot,sze[u]=1,mx[u]=dep[u];
	for(int i=hd[u];i;i=edge[i].nxt) {
		int v=edge[i].to;
		dep[v]=dep[u]+1,dfs(v),sze[u]+=sze[v],mx[u]=max(mx[u],mx[v]);
	}
	return ;
}
inline pair<int,ll> query(int pos) {
	int ans1=0; ll ans2=0;
	while(pos) ans1+=cnt[pos],ans2+=val[pos],pos-=pos&-pos;
	return {ans1,ans2};
}
inline void update(int pos,const int v) {
	while(pos<=n) cnt[pos]++,val[pos]+=v,pos+=pos&-pos;
	return ;
}
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
int main() {
	IO>>n>>m;
	ffor(i,2,n) {int f; IO>>f; add_edge(f,i);}
	dep[1]=1,dfs(1);
	int mxdep=*max_element(dep+1,dep+n+1);
	ffor(i,1,m) IO>>w[i]>>d[i],add_q(min(dep[w[i]]+d[i],mxdep),i);
	ffor(i,1,n) add_u(dep[i],(i));
	ffor(i,1,mxdep) if(uhd[i]+qhd[i]) {
		for(int j=uhd[i];j;j=unxt[j]) update(dfn[uval[j]],i);
		for(int j=qhd[i];j;j=qnxt[j]) {
			int id=qval[j];
			auto pr1=query(dfn[w[id]]+sze[w[id]]-1),pr2=query(dfn[w[id]]-1);
			ans[id]+=1ll*(1+d[id]+dep[w[id]])*(pr1.first-pr2.first)-(pr1.second-pr2.second);
		}
	}
	ffor(i,1,n) val[i]=cnt[i]=uhd[i]=0;
	ffor(i,1,n) add_u(mx[i],i);
	ffor(i,1,mxdep) if(uhd[i]+qhd[i]) {
		for(int j=uhd[i];j;j=unxt[j]) update(dfn[uval[j]],i);
		for(int j=qhd[i];j;j=qnxt[j]) {
			int id=qval[j];
			auto pr1=query(dfn[w[id]]+sze[w[id]]-1),pr2=query(dfn[w[id]]-1);
			ans[id]-=1ll*(d[id]+dep[w[id]])*(pr1.first-pr2.first)-(pr1.second-pr2.second);
		}
	}
	ffor(i,1,m) printf("%lld\n",ans[i]);
	return 0;
}
```
