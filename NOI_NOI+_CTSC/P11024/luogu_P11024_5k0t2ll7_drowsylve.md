感觉像是见过的题，有意思，但是不会，所以学了一下官解。

- hint：类似的染色问题，很套路的从后往前考虑问题；类似的构造问题，可以往建图的方向思考。

构造题先考虑不合法，由于某些位置可能无色，所以可以用前缀和维护一下染过色的地方筛掉一部分不合法。

至此我们先假设当前有解，从最后一次染色开始向前考虑。有一个比较显然的贪心是找到一次操作 $i$，使得 $b_{l_i}$ 到 $b_{r_i}$ 都为 $c_i$，则此次操作所覆盖的部分在此前可以任意进行操作，把这部分颜色记为**任意色**，意味在之后的过程中可以匹配任意的 $c$。

于是我们有了一个 $O(NM)$ 的做法，如果当前找不到合法的操作说明无解，否则贪心的继续向前考虑。由于每次可匹配的颜色集合是不减的，易证此做法是不劣的。

接下来我们先考虑特殊性质 A，此时我们可以认为操作和颜色是一一对应的。可以构建一个线段树结构，把每操作都拆分为线段树上的 $\log$ 个区间并与这些区间建边，对于每个 $b_i$ 找到在线段树上的 $\log$ 个祖先并建立关系。**注意：这里的建边只是大概描述，实现时因为若干细节不一定准确。**

先从每个操作点出发，跑一个拓扑排序。意会一下，相当于先找到没有任何限制的点，即入度为 0 的线段树上的点，并且解放这些子树中点的限制，对应了最开始做法中记为任意色的操作，这样可以接着找到下一个入度都为 0 的颜色（操作）并继续找答案。

此图边数大概是 $O((N+M)\log N)$ 级别的，若跑出了 $m$ 个点的拓扑序，则找到了合法的解，否则无解。

尝试扩展此做法，我们可以沿用线段树上的类似思想。

我们对于线段树上的每个节点维护最小最大颜色，记为 $minc$ 与 $maxc$。尝试对 $minc>maxc$，$minc=maxc$，$minc<maxc$ 进行分讨，分别对应任意色，一种颜色，至少两种颜色。

类似 sub3 的解决方案，首先将操作拆分为若干区间，维护计数器 $d$ 记录这些区间中有多少个区间满足至少两种颜色或者一种颜色但不等于此步骤的颜色（$minc=maxc \ne c_i$），发现当 $d$ 归 0 时，相当于拓扑过程中没有入度了，当前操作已经合法，计入队列 $q$，同时更新包含区间的 $minc$，$maxc$，以及产生的后续影响。

时间复杂度 $O((N+M)\log N)$。有关实现细节，可以参考代码以及注释。


```cpp
bool M1;
#include<bits/stdc++.h>
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<'\n'
//#define int long long
//#define double long double
#define ll long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
using namespace std;
template<typename T> void ckmin(T &x,T y){x=min(x,y);}
template<typename T> void ckmax(T &x,T y){x=max(x,y);}
const int N=500005;
const int inf=1e9;
const int mod=1000000007;
int n,m;
pii a[N];
int b[N],col[N],d[N];
int pre[N];
queue<int> q;
struct Sgt{
	struct node{
		int mi,mx;
		vector<int> cov;
		node(){mi=inf,mx=-inf;}
	}c[N<<2];
	int vis[N<<2];
	void pu(int p){
		c[p].mi=min(c[p<<1].mi,c[p<<1|1].mi);
		c[p].mx=max(c[p<<1].mx,c[p<<1|1].mx);
	}
	void build1(int l,int r,int p,int ql,int qr,int x){
		if(ql<=l&&r<=qr){
			c[p].cov.pb(x);
			d[x]++;
			return;
		}
		int mid=l+r>>1;
		if(ql<=mid) build1(l,mid,p<<1,ql,qr,x);
		if(qr>mid) build1(mid+1,r,p<<1|1,ql,qr,x);
	}
	void build2(int l,int r,int p){
		if(l==r){//注意无色的地方不应该计入。 
			if(b[l]) c[p].mi=c[p].mx=b[l];
			return;
		}
		int mid=l+r>>1;
		build2(l,mid,p<<1);
		build2(mid+1,r,p<<1|1);
		pu(p);
	}
	void check(int p){
		if(c[p].mi<c[p].mx) return;
		if(c[p].mi==c[p].mx&&vis[p]) return;
		if(c[p].mi>c[p].mx){
			for(int x:c[p].cov) if(--d[x]==0) q.push(x);
			c[p].cov.clear();//这里清空是避免后续重复操作。 
			return;
		}
		vector<int> cur;
		for(int x:c[p].cov){
			if(col[x]==c[p].mi){
				if(--d[x]==0) q.push(x);
			}else{
				cur.pb(x);
			}
		}
		c[p].cov=cur;//如果颜色与目标颜色不相同的话要保留，否则清空避免重复。 
		vis[p]=1;//被释放的区间不用再操作了，不记的话会T一些点。 
	}
	void dfs(int l,int r,int p){
		check(p);
		if(l==r) return;
		int mid=l+r>>1;
		dfs(l,mid,p<<1),dfs(mid+1,r,p<<1|1);
	}
	void mdf(int l,int r,int p,int ql,int qr){
		if(c[p].mx<c[p].mi) return;//已经操作过，则子树中都应该操作过了。 
		if(ql<=l&&r<=qr){
			c[p].mi=inf,c[p].mx=-inf;
			check(p);
			//此处不同于一般线段树，无需return，原因是需要对于子树中的每个点都进行更改。 
			//由于每个点改为任意色后只会操作一次，所以复杂度是对的。 
		}
		if(l==r) return;
		int mid=l+r>>1;
		if(ql<=mid) mdf(l,mid,p<<1,ql,qr);
		if(qr>mid) mdf(mid+1,r,p<<1|1,ql,qr);
		pu(p);
		check(p);
	}
}sgt;
bool M2;
signed main(){
//	look_memory;
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>a[i].fr>>a[i].sc>>col[i];
		sgt.build1(1,n,1,a[i].fr,a[i].sc,i);//拆分区间，维护d 
		pre[a[i].fr]++,pre[a[i].sc+1]--;
	}
	for(int i=1;i<=n;i++) cin>>b[i];
	sgt.build2(1,n,1);//颜色 
	for(int i=1,sum=0;i<=n;i++){//判掉一些无解。
		sum+=pre[i];
		if((sum&&!b[i]) || (!sum&&b[i])){cout<<"NE";return 0;}
	}
	sgt.dfs(1,n,1);//类似拓扑中先找出入度为0的点。 
	vector<int> ans;
	while(!q.empty()){
		int u=q.front();q.pop();
		sgt.mdf(1,n,1,a[u].fr,a[u].sc);//更新这部分为任意色。 
		ans.pb(u);
	}
	if(ans.size()<m){cout<<"NE";return 0;}
	reverse(ans.begin(),ans.end());//倒序输出 
	cout<<"DA\n";
	for(int x:ans) cout<<x<<" ";
	cout<<"\n";
	return 0;
}

```
若有疏漏，欢迎评论私信指出！
