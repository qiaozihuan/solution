起初考虑以 $s$ 为根，则每次都要往下走。但是这样一来 $s\to t$ 不能很好地和其他操作区分开来，所以改成以 $t$ 为根，这样每一步都是往上走了。

我们不难发现有一个神秘权值 $f_x$，满足老鼠会尽可能往 $f_x$ 大的走。多余的操作来源于老鼠向下走，所以我们**估计** $f_x$ 为**向下**往 $x$ 走会给管理员多带来的操作次数。

显然每次要炸最大的子树，老鼠就会走第二大的子树，因为最终要往上走，所以往下走最终都得回来，我们**定义** $f_x$ 为从 $x$ 启动再回家的最小成本，显然有 $f_u=\text{2nd}\max f_v+n_v-1+1$（其中 $n_v$ 表示 $u$ 的儿子 $v$ 的个数），表示从某个 $v$ 进去的边不用砍掉，但是要复原，等走出来的那一刻，又被烧毁了。

观察样例解释，我们发现只要困住老鼠，我们就能改天换地了。等老鼠被放出来的那一刻，它就只能追随我们给他的唯一路径走了。因为改天换地砍掉的边无论如何都要被砍掉，所以我们还不如一把他困住就砍。

具体地，我们定义 $cnt_u$ 表示从 $t$ 走到 $u$ 中间有几条没用的边。只要老鼠走进一个子树，我们就可以用 $f_v+cnt_{u}+[u=s]$ 的代价困住老鼠，把没用的边权砍了，再复原相应的边，看着老鼠走出大山。

但是老鼠很聪明，他可以跳过任何子树。一旦往上飞，就回不来了。所以我们可能扑了个空，但是不一定……我们没法确定啥时候会扑空啥时候不会扑空。**换句话说，这是一个动态的过程，无法直接用常规方法去做。**

因此我们考虑二分。在确定了上界之后，这就变成了一个判定问题。

既然是判定，那么我们就模拟从下往上跳的过程，每到一个点就枚举当前子树，如果可能被爆（$f_v+cnt_{u}+[u=s]>cur_k$），那就给他提前割掉。否则老鼠进去了就直接启动，反正次数足够，万事大吉。

考虑[这篇帖子](https://www.luogu.com.cn/discuss/348351?page=3)的疑问，我们回到 $cnt$ 的定义，$cnt$ 表示如果在此启动，还要砍掉几条边。

如果有一条边已经被砍掉了，那么 $cnt$ 自然已经被扣掉了 $1$（**因为这条边已经被砍掉了，不用再砍第二次了**），与其一同被扣掉的就是 $cur_k$ 的 $1$，二者相互被抵消。这就是为什么在对一个点做决策时，$cur_k$ 中途不用变化。

接下来暴力判定即可。往上跳了 $x$ 格，意味着我们现在有 $x$ 个机会。如果当前需要的机会太多了，判定失败，这个操作上限还不够用。

二分上界是 $n$，因为实在不行我们可以把 $t-s$ 以外的边全砍了，也不到 $n$ 条。特判 $s=t$ 的情况，二分下界要取 $0$。

```cpp
#include<bits/stdc++.h>
#define fs(i,x,y,z) for(int i=x;i<=y;i+=z)
#define ft(i,x,y,z) for(int i=x;i>=y;i+=z)
#define ll long long
#define ull unsigned long long
#define db double
#define ms(a,b) memset(a,b,sizeof(a))
#define sz(a) sizeof(a)
#define pii pair<int,int>
#define mid ((l+r)>>1)
using namespace std;
const int rw[]={-1,0,1,0,-1,1,-1,1},cl[]={0,1,0,-1,-1,1,1,-1};
const int N=2000001,inf=0x3f3f3f3f;
inline int read(){
	int date=0,w=1;char c=0;
	while(c<'0'||c>'9'){if(c=='-')w=-1;c=getchar();}
	while(c>='0'&&c<='9'){date=date*10+c-'0';c=getchar();}
	return date*w;
}
vector<int> e[N];
int n,t,s,fa[N],sons[N],resu[N],deg[N],dp[N];//vis[i]=1表示i有统战价值，son[i]，son2[i]表示前两重的儿子 
void dfs0(int now,int f){
	int son=0,son2=0;
	fa[now]=f,sons[now]=deg[now]-bool(f);//你有父亲吗？ 
	if(f) resu[now]+=sons[now]-1;//总有一条边是u\to v 
	for(auto v:e[now]){
		if(v==f) continue;resu[v]=resu[now];
		dfs0(v,now);if(dp[v]>dp[son]) son2=son,son=v;
		else if(dp[v]>dp[son2]) son2=v;
	}
	dp[now]=dp[son2]+sons[now]-1+1;//要图几次，特别地，还要一个1代表复原1 
}
bool chk(int g){
	int need=0,pre=0,now=1;
	for(int u=s;u!=t;u=fa[u]){ 
	//	if(g==2)cout<<u<<' '<<need<<"?\n";
		int cur=need;//除了我要砍掉几个人 
		for(auto v:e[u])
			if(v==pre||v==fa[u]);else{
			//	(g==2)&&cout<<dp[v]<<','<<resu[now]<<','<<v<<','<<now<<'\n';
			if(dp[v]+resu[u]+bool(u==s)+cur>g) need++;
		}
		//如果照常爆了的代价大于tme，那你必须杀
		//否则的话，进来这个子树，直接——启动！ 
		if(need>min(now,g)) return 0; 
		//v照样砍，now其他边也得砍掉，如果可以允许滞留的话就留下来 
		//特别地，起点本身是大家一起图图图
		//我们计算时会扣掉一个叉边，但是你得加上去啊，如果下面空了的话那也得和你爆了 
	//	if(g==2) cout<<u<<' '<<need<<'\n';
		pre=u;now++;
	}
	return 1;//归家之路 
}
signed main(){
	n=read(),t=read(),s=read();
//	printf("%d",n+m);
	fs(i,1,n-1,1){
		int u=read(),v=read();deg[u]++,deg[v]++;
		e[u].push_back(v);e[v].push_back(u);
	}
	dfs0(t,0);
//	fs(i,1,n,1) cout<<dp[i]<<'$'<<resu[i]<<'\n';
	int l=0,r=n,res=0;while(l<=r){
		if(chk(mid)) res=mid,r=mid-1;
		else l=mid+1;
	}cout<<res;//<<' '<<chk(res);
	return 0;
}
```
