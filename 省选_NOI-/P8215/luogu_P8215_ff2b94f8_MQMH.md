这是我近期来做的比较有意思的网络流题了，想的时候好几次错过正解，最后脑子一掰想明白了 ~~（绝对不是我把选和不选搞反了）~~

做这道题建议先对最小割有充足的认识，先把像小 M 的作物这类经典的贡献计算问题搞懂再说。



---



# 正片

对于一个人**同意**或**不同意**，我们首先能想到最小割，我在这里以选源点 $s$ 集合代表同意，选汇点 $t$ 集合代表不同意。



---



## part1 个人的同意与不同意

我们首先搞明白，贡献到底是什么 ~~绝对不是因为我在这上面搞了半小时~~。按最小割套路，我们把每个人看做一个点，由 $s$ 向每个点连边，再由每个点向 $t$ 连边。

至于边权，想明白，我们把不满值转化为贡献的思想。当同意时，他会获得 $d_i$（不同意的不满值）的贡献，反之，不同意时，会获得 $c_i$（同意的不满值）的贡献。按这个设边权就行。



---



## part2 队内选择不同产生的不满值

下一步是对于组内两人选择不同所产生的不满值 $e_i$，这个比上面还简单。会最小割就知道，两人选择不同时，必有一个人没割 $s$ 的边，一个人没割 $t$ 的边，我们只需要在两点间连边就必定产生 $s \to t$ 的路径，我们就需要再割边，可以用这一点来计算两人选择不同的不满值。

不懂看图（这个 jb 是用来更清楚的看边的）。

![](https://cdn.luogu.com.cn/upload/image_hosting/4klnekz4.png)



---



## part3 喜欢关系（重点

接下来是不一样的部分，**喜欢关系**。

这个初看真是令人头大（削除走路人同款），事实上只要对最小割计算贡献足够熟悉就能想明白。

对于每个 $A$ 喜欢 $B$，有两种产生贡献的方式：

1. $A$ 的队伍不合作，但 $B$ 表决**同意**，产生 $a$ 的不满。

2. $A$ 表决**不同意**，但 $B$ 的队伍合作，产生 $b$ 的不满。



---



### 小 part 合作关系

对很多人不好想的是怎么表达**合作**关系，事实上很简单。参考小 M 的作物那类划分题，当两人都处于 $s$ 集合，就先**假定为合作关系**，那么我们对每个队伍建立虚点，虚点向对内成员连容量 $inf$ 的边表示只有两个都处于 $s$ 集合才会**合作**。（这里没有像其他划分问题那样由 $s$ 向他连边是因为**合作**关系本身没有贡献）

图就不画了（很基础）。

---

再回到上面的喜欢关系，这两种情况就可以这样表示（设 $Ax$ 为 $A$ 所在组的虚点，$B$ 同理）：

1. 当 $Ax$ 没有被选到 $s$ 集合且 $B \to t$ 的边被割了。

2. 当 $s \to A$ 的边被割了且 $Bx$ 被选到了 $s$ 集合。

接下来我们就可以像是处理**组内选择不同**关系那样，在这两点间建一条边使得出现一条新的 $s \to t$ 的路径，新的边需要被割掉或换一种割边方式才保证不存在 $s \to t$ 的路径。

具体建图如下

1. 连 $B \to Ax$ 容量为 $a$。

2. 连 $Bx \to A$ 容量为 $b$。

总体建出来的图大概这样（$2$ 喜欢 $4$）：

![](https://cdn.luogu.com.cn/upload/image_hosting/85gf7cwd.png)

有点乱别见谅

这时，会有很多人有一个疑问：及时一个组内都**同意**，那么是不是也可以不**合作**以此抚慰某些舔狗的心减少不满值呢？

这就是为什么我建图时说的是**假定**。当一个虚点 $x$ 在图中没有流量能进入时，自然说明选到 $s$ 集合中产生的**合作**关系是**无贡献**的，也就是说，**它不会参与到 $s \to t$ 路径中**，自然在跑最小割的过程中不会管这个点，相当于爱 jb 选哪个选哪个。当这个点能完整地流出流量与流入流量时，说明它真正的**参与**到了 $s \to t$ 的路径中，**产生了贡献**，这时会在最小割过程中为该点划分集合。在本题中，每个虚点就是这样被选在 $s$ 或 $t$ 集合中的。

说完长篇大论，看看代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=1e5+10,M=5e6+10,inf=0x3f3f3f3f3f3f3f3f;
ll to[M<<1],nxt[M<<1],w[M<<1],bh[N],tot=1;
ll head[N],st[N];
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;
//	cout<<u<<" "<<v<<" "<<z<<'\n';
	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
}
ll s,t;
inline bool bfs(){
	for(ll i=s;i<=t;i++){
		head[i]=bh[i];
		vis[i]=0;
		st[i]=0;
	}
	queue<ll>q;
	q.push(s);
	st[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();q.pop();
//		cout<<u<<'\n';
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&!st[v]&&v!=s){
				st[v]=st[u]+1;
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return st[t];
}
ll mxf=0;
ll dic(ll u,ll flow){
//	cout<<u<<" "<<flow<<'\n';
	vis[u]=1;
	if(u==t){
		mxf+=flow;return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&(!vis[v]||v==t)&&st[v]==st[u]+1){
			ll jb=dic(v,min(w[i],flow));
			w[i]-=jb,w[i^1]+=jb;
			zy+=jb;flow-=jb;
			if(!flow)break;
		}
	}
	vis[u]=0;
	return zy;
}//优质のdinic 
ll n,m,rn;
inline ll lyg(ll u){
	return (u%2)?u+1:u-1;
}//求这个队伍中另一个人（不过没什么用 
int main(){
	n=read(),m=read();
	rn=2*n;
	s=0;t=rn+n+1;
	for(ll i=1;i<=n;i++){
		ll u=i*2-1;
		ll x=rn+i;
		ll c=read(),d=read(),e=read();
		add(s,u,d),add(u,t,c);
		add(u,lyg(u),e);
		add(x,u,inf);
		
		u=i*2;
		c=read(),d=read(),e=read();
		add(s,u,d),add(u,t,c);
		add(u,lyg(u),e);
		add(x,u,inf);
	}//不良码风不要学 
	for(ll i=1;i<=m;i++){
		ll u=read(),v=read(),a=read(),b=read();
		ll ux=rn+(u+1)/2,vx=rn+(v+1)/2;
		add(v,ux,a);
		add(vx,u,b);
	}
	while(bfs()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	cout<<mxf;//本题求的就是最小割 
}

```

这是我写的最长的题解了，写到十点半连打歌时间都没有了，对了，还有 ave mujika 更新。
