给一个（自认为）好理解好写一些的做法。

这里我们把左括号看作 $1$，右括号看作 $-1$。令 $d_u$ 为根到 $u$ 的括号之和，$mn_u$ 为 $u$ 子树内 $d$ 的最小值。

考虑固定集合的根后一个点要满足哪些条件才可能出现在集合中。设固定根为 $r$，根一定是左括号，目前深度为 $h=d_{\operatorname{father}(r)}=d_r-1$。（若 $r=1$ 把父亲深度看成 $0$）如果它到某个子树内点 $v$ 的路径是合法路径，当且仅当：路径上每个点的 $d$ 都不低于 $h$ 且 $d_v=h$。因为只有这样才能保证没有右括号多余左括号以及在终点时右括号数等于左括号数。

那么一个 $v$ 能出现在以 $r$ 为根的集合中需要：

* 从 $r$ 到 $v$ 的路径上没有低于 $h$ 的 $d$。
* $mn_v \leq h$。

所以对于以 $r$ 为根的集合大小就是同时满足这两点条件的点的数量。

想必你已经会了暴力枚举根然后统计的 $O(n^2)$ 做法了。考虑怎么优化。

我们可以不枚举每个点，一次 dfs 算出所有点的答案。在 dfs 时维护一个数组 $t_h$ 表示目前遍历且未因为右括号数量过多作废的点中能给根的深度为 $h$ 产生贡献的满足条件的点的数量。

考虑某个点 $x$ 什么时候能给深度为 $h$ 的点产生贡献。前面已经提到，$mn_u \leq h$ 时可以。所以一个点贡献的深度区间为 $[mn_x,+\infty)$。相当于当遍历点 $x$ 时把这个区间全部加 $1$。

那么什么时候右括号会过多呢？设当前在点 $u$，某个儿子是点 $v$ 且 $v$ 是右括号。设 $h=d_u$，则 $d_v=h-1$，也就是说 $v$ 的整个子树对 $h$ 的贡献都要作废。这个时候就需要回滚，撤销贡献。

由于记录的是目前全局的答案，统计 $u$ 的答案时需要先记录已有的答案最后减去。操作相当于区间加、单点查，用树状数组维护。

代码很好写。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define lglg long long
#define int long long
#define fr for
using namespace std;

inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=1e6+7,base=5e5+3,md=1e9+7;
char s[N];
vector<int>G[N];
int d[N],mn[N],st[N];
namespace fwt{
	int tr[N];
	#define lb(x) (x&(-x))
	void add(int x,int k){x+=base;
		while(x<N){
			tr[x]+=k;x+=lb(x);
		} 
	}
	void add(int l,int r,int k){
		add(l,k);add(r+1,-k);
	}
	int qry(int x){
		int res=0;x+=base; 
		fr(;x;x-=lb(x))res+=tr[x];
		return res;
	}
}
void dfs1(int u,int fa){
	d[u]=d[fa]+(s[u]=='('?1:-1);
	mn[u]=d[u];
	fr(auto v:G[u]){
		if(v==fa)continue;
		dfs1(v,u);
		mn[u]=min(mn[u],mn[v]);
	}
}
int ans;
void dfs2(int u,int fa){
	if(s[u]=='('){
		st[u]=fwt::qry(d[u]-1);
	}
	fwt::add(mn[u],base,1);
	fr(auto v:G[u]){
		if(v==fa)continue;
		if(s[v]==')'){
			int stt=fwt::qry(d[u]);
			dfs2(v,u);
			int ed=fwt::qry(d[u]);
			fwt::add(d[u],d[u],-(ed-stt));
		}
		else dfs2(v,u);
		
	}
	if(s[u]=='('){
		int cnt=fwt::qry(d[u]-1)-st[u];
		if(cnt>=2)ans=max(ans,cnt);
	}
}
signed main(){
	// freopen("Declaration.in","r",stdin);
	// freopen("Declaration.out","w",stdout);
	int n=read();
	scanf("%s",s+1);
	fr(int i=1;i<n;i++){
		int u=read(),v=read();
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1,0);
	cout<<ans;
	return 0;
}/*

3
())
1 2
1 3

8
()))())(
1 2
1 3
3 4
3 5
3 6
5 7
2 8
*/


```

:::
