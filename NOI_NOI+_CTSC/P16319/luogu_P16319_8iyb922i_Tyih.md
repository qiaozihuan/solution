# Solution

令 $w_{l,r}$ 表示所有被 $[l,r]$ 覆盖的线段权值总和，$f_{t,i}$ 和 $g_{t,i}$ 表示删了 $t$ 条边，第 $i$ 条线段是/否被选中的权值和最大值。

有：

$$
f_{t,i}=\max_{i'=1}^i\{g_{t,i'}+w_{i'+1,i}\}\\
g_{t,i}=\max(g_{t-1,i-1},f_{t-1,i-1})
$$

首先需要考虑如何维护 $w$ 的值。

可以从小到大枚举 $r$，对于一个区间 $[l,r,v]$，对于所有的 $l'<l$ 的 $w_{l',r}$ 加 $v$。

可以用线段树动态维护，复杂度 $\mathcal{O}(n^2\log n+nm)$。

设 $pos_i$ 表示 $i$ 之前最大位置的下标，$pos$ 的值可以分成若干段每一段对应的位置的值是递增的。每次对 $j$ 进行前缀 $+v$ 操作相当于将 $j$ 对应的段与下一段的差值减小 $v$。若这一段的值比下一段的值大，就合并两段，可以用并查集维护每个点所在的段。

由于每一段的值是递增的，相当于只要求最后一段对应的值，只用在最大值处更新具体数值，其他段只用维护差值。复杂度 $\mathcal{O}(n(n+m)\alpha(n))$。

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H_DS{
	int tot,nxt[N],fa[N],pos[N];
	ll mx_val,val[N];
	inline void clear(){
		fill(nxt+1,nxt+1+tot,0);
		fill(fa+1,fa+1+tot,0);
		fill(pos+1,pos+1+tot,0);
		fill(val+1,val+1+tot,0);
		mx_val=tot=0;
	}
	inline int find(int x){
		if(x==fa[x]) return x;
		return fa[x]=find(fa[x]);
	}
	inline void insert(int p,ll v){
		pos[p]=++tot;fa[tot]=tot;
		if(v>mx_val){//若为最大值
			val[tot]=v-mx_val;//更新差值
			nxt[find(tot-1)]=tot;
			mx_val=v;
		}
		else fa[tot]=fa[find(tot-1)];//直接与上一个数合并
	}
	inline void add(int p,ll v){//前缀加
		p=find(pos[p]);
		int tp=p;
		while(1){
			if(!nxt[p]) return mx_val+=v,void();//为最后一段
			if(val[nxt[p]]>v) return val[nxt[p]]-=v,void();//若加的数比差值小，则合并结束
			v-=val[nxt[p]];fa[nxt[p]]=p;p=nxt[p];nxt[tp]=nxt[p];//更新
		}
	}
}
namespace H_H{
	int n,m;
	ll f[2][N],g[2][N],s[N],ans[N];
	vector<PLL> lp[N];
	inline void init(){
		for(int i=1;i<=n;i++) lp[i].clear();
		fill(f[0],f[0]+1+n,0);fill(g[0],g[0]+1+n,0);
		fill(f[1],f[1]+1+n,0);fill(g[1],g[1]+1+n,0);
		fill(s,s+1+n,0);
	}
	void solve(){
		cin>>n>>m;
		init();
		for(int i=1,l,r,v;i<=m;i++){
			cin>>l>>r>>v;
			l++;
			lp[r].eb(l,v);
		}
		for(int i=1;i<=n;i++){
			for(auto tp:lp[i]) s[i]+=tp.second;
		}
		for(int i=1;i<=n;i++) s[i]+=s[i-1];
		for(int i=1;i<=n;i++){
			f[0][i]=s[i],g[0][i]=s[i-1];//t=0
		}
		ans[n]=s[n];
		for(int t=1;t<=n;t++){
			H_H_DS::clear();
			fill(f[t&1],f[t&1]+1+n,0);fill(g[t&1],g[t&1]+1+n,0);//滚动
			H_H_DS::insert(t,0);
			for(int i=t+1;i<=n;i++){
				for(auto tp:lp[i]){
					int l=tp.first-1;ll v=tp.second;
					if(l>=t) H_H_DS::add(l,v);
				}
				g[t&1][i]=max(f[(t&1)^1][i-1],g[(t&1)^1][i-1]);
				H_H_DS::insert(i,g[t&1][i]);
				f[t&1][i]=H_H_DS::mx_val;
			}
			ans[n-t]=max(f[t&1][n],g[t&1][n]);
		}
		for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
		cout<<"\n";
	}
	int main(){
		int T=1;
		cin>>T;
		while(T--) solve();
		return 0;
	}
}
int main(){	
	IOS;H_H::main();
	return 0;
}
```
