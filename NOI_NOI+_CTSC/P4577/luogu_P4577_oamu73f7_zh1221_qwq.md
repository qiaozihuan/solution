提示：做法是大便，仅供思路参考，想要学习时空复杂度更优的做法请看别的题解。

考虑设 $f_{i,j}$ 表示 $i$ 的子树内最小值 $\geq j$ 的最大值，写成 $\geq$ 是为了保证数组单调递减。

转移是 

$$f_{i,j}=\sum_{u\in son(i)}f_{u,j}$$

$$f_{i,w_i}=\sum_{u\in son(i)}f_{u,w_i}+1$$

考虑用线段树优化转移，直接暴力建肯定是不行的，我们考虑动态开点线段树，假设我们现在已经有了 $u$ 孩子的所有转移线段树该如何转移。

考虑 `dsu on tree`，我们先继承重儿子的线段树，然后考虑将轻儿子往 $u$ 上合并。

我们直接将轻儿子子树内的所有可能作为最小值的权值全部都拎出来记为数组 $g$，然后从小到大按值排序。

考虑当前值是 $g_i$，我们可以将其转移到 $\leq g_i$ 的所有值

根据开头所述，$f$ 值是单调递降的，所以 $f_{son,g_i}$ 实际上是对 $g_{i-1}+1$ 到 $g_i$ 做区间加的贡献。

然后第二种转移还需要加一个 $1$，为了保持单调递减的特性需要做一个前缀 `checkmax`。（线段树二分做区间加也可以，但是时空复杂度一样）。

最后根线段树里的 $f_{rt,1}$ 就是答案。

`dsu on tree` 保证每个点只会被拎出来 $\log$ 次，所以复杂度为 $\mathcal O(n\log^2n)$，但是空间貌似也是 $\mathcal O(n\log^2n)$ 的（？）但是常数极小根本卡不满。

:::info[卡空间]

可以将所有操作全部变为前后缀操作，并且由于查询是单点查询可以只用记 `tag`，卡的最多的是加一个回收空间，就是轻儿子在合并到父亲之后线段树节点可以重新利用，加完就过了。

:::

:::info[代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define bui __builtin_popcountll
#define pii pair<int,int>
#define se second
#define fi first
#define mid (l+r>>1)
#define qwq cout<<"----------------------------------------------------------------------";
const int inf=1e18;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
void prt(int x){
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else prt(x/10),putchar(x%10+'0');
}
int ksm(int x,int y,int mod){
	int ans=1;
	while(y){
		if(y&1ll)ans=ans*x%mod;
		y>>=1;
		x=x*x%mod;
	}
	return ans;
}
const int N=2e5+5;
int gcd(int x,int y){return (y)?gcd(y,x%y):x;}
int max(int x,int y){return (x>y)?x:y;}
int min(int x,int y){return (x<y)?x:y;}
int n;
struct segment_tree{
	int rt[N];
	int p[N*60],cnt;
	struct {
		int ls,rs,tag,tg;
	}a[N*60];
	int add(){
		return p[cnt--];
	}
	void pushdown(int u){
		if(!a[u].tag&&!a[u].tg)return ;
		if(!a[u].ls){
			a[u].ls=add();
		}
		a[a[u].ls].tag+=a[u].tag;
		a[a[u].ls].tg+=a[u].tag;
		a[a[u].ls].tg=max(a[a[u].ls].tg,a[u].tg);
		if(!a[u].rs){
			a[u].rs=add();
		}
		a[a[u].rs].tag+=a[u].tag;
		a[a[u].rs].tg+=a[u].tag;
		a[a[u].rs].tg=max(a[a[u].rs].tg,a[u].tg);
		a[u].tag=0;
		a[u].tg=0;
	}
	void update(int u,int l,int r,int lx,int rx,int val){
		if(lx>rx)return;
		if(l==lx&&r==rx){
			a[u].tag+=val;
			a[u].tg+=val;
			return ;
		}
		pushdown(u);
		if(lx<=mid){
			if(!a[u].ls){
				a[u].ls=add();
			}
			update(a[u].ls,l,mid,lx,min(mid,rx),val);
		}
		if(rx>mid){
			if(!a[u].rs){
				a[u].rs=add();
			}
			update(a[u].rs,mid+1,r,max(lx,mid+1),rx,val);
		}
	}
	void assign(int u,int l,int r,int lx,int rx,int val){
		if(l==lx&&r==rx){
			a[u].tg=max(a[u].tg,val);
			return ;
		}
		pushdown(u);
		if(lx<=mid){
			if(!a[u].ls){
				a[u].ls=add();
			}
			assign(a[u].ls,l,mid,lx,min(mid,rx),val);
		}
		if(rx>mid){
			if(!a[u].rs){
				a[u].rs=add();
			}
			assign(a[u].rs,mid+1,r,max(lx,mid+1),rx,val);
		}
	}
	int query(int u,int l,int r,int p){
		if(!u)return 0;
		if(l==r){
			return max(a[u].tag,a[u].tg);
		}
		pushdown(u);
		if(p<=mid){
			return query(a[u].ls,l,mid,p);
		}
		return query(a[u].rs,mid+1,r,p);
	}
	void reuse(int u,int l,int r){
		if(!u)return ;
		p[++cnt]=u;a[u].tag=a[u].tg=0;
		if(l==r)return ;
		reuse(a[u].ls,l,mid);
		reuse(a[u].rs,mid+1,r);
		a[u].ls=a[u].rs=0;
	}
}st; 
vector<int>v[N];
int g[N],top;
int sz[N];
int w[N],lsh[N],fa[N];
void get(int x){
	g[++top]=x;
	for(int i=0;i<v[x].size();i++){
		int u=v[x][i];
		if(u==fa[x])continue;
		get(u);
	}
}
bool cmp(int x,int y){
	return w[x]>w[y];
}
void dfs(int x){
	int son=0;
	sz[x]=1;
	for(int i=0;i<v[x].size();i++){
		int u=v[x][i];
		if(u==fa[x])continue;
		fa[u]=x;
		dfs(u);
		sz[x]+=sz[u];
		if(sz[u]>sz[son])son=u;
	}
	if(!son){
		st.rt[x]=st.add();
		st.update(st.rt[x],1,n,1,w[x],1);
		return ;
	}
	st.rt[x]=st.rt[son];
	for(int i=0;i<v[x].size();i++){
		int u=v[x][i];
		if(u==fa[x]||u==son)continue;
		top=0;
		get(u);
		sort(g+1,g+top+1,cmp);
		int la=0;
		for(int j=1;j<=top;j++){
			st.update(st.rt[x],1,n,1,w[g[j]],st.query(st.rt[u],1,n,w[g[j]])-la);
			la=st.query(st.rt[u],1,n,w[g[j]]);
		}
		st.reuse(st.rt[u],1,n);
	}
	st.assign(st.rt[x],1,n,1,w[x],st.query(st.rt[x],1,n,w[x])+1);
}
void sl(){
	for(int i=1;i<N*60;i++){
		st.p[++st.cnt]=N*60-i;
	}
	cin>>n;
	for(int i=1;i<=n;i++){
		w[i]=read();
		lsh[i]=w[i];
	}
	sort(lsh+1,lsh+n+1);
	int tot=unique(lsh+1,lsh+n+1)-(lsh+1);
	for(int i=1;i<=n;i++){
		w[i]=lower_bound(lsh+1,lsh+tot+1,w[i])-lsh;
	}
	for(int i=1;i<n;i++){
		int x=read(),y=i+1;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs(1);
	cout<<st.query(st.rt[1],1,n,1);
}
signed main(){
	int t=1;
//	t=read();
	while(t--)sl();
	return 0;
}


```


:::

:::info[小彩蛋]

第一发代码的离散化写错了，他过了。。

:::
