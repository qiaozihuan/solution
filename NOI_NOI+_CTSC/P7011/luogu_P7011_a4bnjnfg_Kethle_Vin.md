# 题意
一个 $N$ 个点的树，点有点权，有当前值 $now$，第一次到达每个点 $x$ 时 $now \gets now+Val_x$，任何时刻 $now$ 不能小于 $0$，每次可以从一个点移动到相邻的点上，问能否移动到 $T$。
# 解题
考虑给每个点一些值 $(p,g)$ 表示进入这个点的子树内某个连通块转一圈再出来对 $now$ 的影响等价于 $now$ 先减小 $p$，再增加 $g$，我们考虑如何从子孙合并出租先的答案，令 $S_X$ 表示 $X$ 号点的子树内所有 $(p,g)$ 方案组合的集合，这里默认按 $p$ 从小到大排序，原因待会说。

当处理 $X$ 号节点时，子树内其他点的 $(p,g)$ 已经处理完了，但是要使用任何 $X$ 子树内的节点都要经过 $X$，所以这样考虑：

设 $(p,g)$ 表示从 $X$ 点走的方案。

若 $p>g$，说明这时候进入 $X$ 子树会亏本，亏本就肯定不走了，走了也是亏，这样可能会错误的放弃掉子树内其他有价值的方案，那么考虑合并 $X$ 和其子树内的其他方案想尽一切办法使得能够回本，因为如果先亏本，再走别的子树回本一定会经过 $X$，那么必须直接合并两个方案，设 $(p',g')$ 表示当前要合并到 $X$ 的方案上的方案，合并方式如下：

若 $p' \le g $，那么走完当前 $X$ 后可以直接用这个方案。令 $ g \gets g + g'$，否则令 $p \gets p' - g$，$g \gets g'$。

这样合并之后，如果仍然没有回本，那么果断清空 $S_X$，不再向上贡献，因为从 $X$ 出发向其子树内无论怎么走都不会回本。

考虑其他要合并的情况，考虑在树上的关系，如果要走 $X$ 子树内部，必须先走 $X$，而我们是按照 $p$ 排序的，所以要把所有 $p' < p$ 的方案和 $X$ 合并，否则可能会跳过 $X$ 瞬移到子树内，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ldl0r86h.webp)

这是非法的，所以这种情况也必须合并上。

对于这题的问题，可以给 $T$ 和一个点权为 $INF$ 的点连一条边，看最后最优结果能不能让收益大于等于 $INF$，在 $1$ 号节点上计算答案是简单的。

然后说一下为什么先采用 $p$ 小的方案最优，考虑若最小的 $p$ 都选不了，那么更大的一定也选不了，若能选，这个方案能存在就说明 $g \ge p$，选了一定不劣，所以这样贪心是对的，至于如何合并两个有序集合并保持有序，可以用可并堆或启发式合并，我是建议用 pb_ds 封装好的配对堆，$O(1)$ 合并和插入还是太优秀了，这样既不用写启发式合并也不用手写可并堆。

最后可并堆的复杂度是 $O(N \log N)$ 的，启发式合并是 $O(N \log ^2 N)$ 的，虽然我不知道为什么我的可并堆没跑过同学的启发式合并。
# 代码
::::success[代码]
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/priority_queue.hpp>
#define D __gnu_pbds::
#define re ree()
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lc(x) (t[ls(x)])
#define rc(x) (t[rs(x)])
#define pii pair<int,int>
#define pll pair<long long,long long>
#define debug(x) cout<<'\n'<<#x<<':'<<x<<'\n';
using namespace std;
inline long long ree(){
long long x=0,f=1;char c=0;while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c-'0');c=getchar();}return x*f;
}
const long long maxn=2e5+7,V=1e9+7,inf=1e18+7,mod=998244353;
long long n,tote,head[maxn],a[maxn],deg[maxn],t,mix[maxn],sum[maxn],usd[maxn],f[maxn],now;
struct node{
	long long to,nxt;
}e[maxn<<1];
inline void add(int x,int y){
	deg[y]++;
	e[++tote].to=y;
	e[tote].nxt=head[x];
	head[x]=tote;
	return ;
}
using namespace __gnu_cxx;
D priority_queue<pll,greater<pll>,D pairing_heap_tag> q[maxn];
inline void merged(int x,int y){
	if(f[x]==f[y]){
		return ;
	}
	q[f[x]].join(q[f[y]]);
	q[f[y]].clear();
	f[y]=f[x];
	return ;
}
void dfs(int x,int fa){
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(y==fa){
			continue;
		}
		dfs(y,x);
		merged(x,y);
	}
	long long p,g;
	if(a[x]>=0){
		p=0;
		g=a[x];
	}
	else{
		p=(-1ll)*a[x];
		g=0;
	}
	while((!q[f[x]].empty())&&(p>g||p>q[f[x]].top().fir)){
		pll tmp=q[f[x]].top();
		q[f[x]].pop();
		if(tmp.fir<g){
			g+=(tmp.sec-tmp.fir);
		}
		else{
			p+=(tmp.fir-g);
			g=tmp.sec;
		}
	}
	if(p>g){
		q[f[x]].clear();
	}
	else{
		q[f[x]].push({p,g});
	}
	return ;
}
int main(){
//	freopen("ball.in","r",stdin);
//	freopen("ball.out","w",stdout);
	int T;
	T=re;
	while(T--){
		now=0;
		for(int i=1;i<=tote;i++){
			e[i]={0,0};
		}
		for(int i=1;i<=n+1;i++){
			a[i]=0;
			f[i]=0;
			usd[i]=0;
			sum[i]=0;
			mix[i]=0;
			deg[i]=0;
			head[i]=0;
			q[i].clear();
		}
		q[n+1].clear();
		tote=0;
		n=re;
		t=re;
		for(int i=1;i<=n;i++){
			a[i]=re;
		}
		for(int i=1;i<n;i++){
			int u,v;
			u=re;
			v=re;
			add(u,v);
			add(v,u);
		}
		a[n+1]=inf;
		add(t,n+1);
		add(n+1,t);
		if(a[1]<0){
			puts("trapped");
			continue;
		}
		if(t==1){
			puts("escaped");
			continue;
		}
		for(int i=1;i<=n;i++){
			f[i]=i;
		}
		f[n+1]=n+1;
		dfs(1,1);
		while(!q[f[1]].empty()){
			pll tmp=q[f[1]].top();
			q[f[1]].pop();
			if(now<tmp.fir){
				break;
			}
			now+=(tmp.sec-tmp.fir);
		}
		if(now>=inf){
			puts("escaped");
		}
		else{
			puts("trapped");
		}
	}
	return 0;
}
```

::::
