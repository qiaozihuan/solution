题目大意：一颗树，每条边有限流（单位时间内的水量），给出初始每个点的水量，多组询问问 $x$ 个单位长度内流到根的水量（水往低处流，只能流到父节点）。

赛时的思路是网络流建模，因为没看到数据范围。建模过程很简单，$s$ 超级原点连向所有非根节点，流量为初始水量，表示限制到每个点的初始水量。然后考虑树上的建模。由于每次询问之前水量是给定的，所以你会发现时间不重要（水不一定一个单位时间只能走一条边，可以多条边，你可以理解成流速无限快，只有流量限制会影响水的移动）。那么我们要操控的就是**最终时刻能通过该边液体总量**。也就是我们把树上的边建模成 $m_it$ 的流量限制。最后 $1$ 连向汇点即可（当然你也可以直接把 $1$ 当做汇点）。

然后这个思路中这个建模思路是比较有价值的（事实上这个东西比直接暴力 DP（暴力模拟移动）还慢，只能过 $n\le 200$）。那么我们考虑改变 $t$ 相当于改变边权。由于直接网络流太困难了，但是**题目是一颗树**（我的思路理论可过 DAG），这是我们还没有用过的条件。那么我们考虑手动模拟这个流的过程，看看有什么特殊的。（注：如果你使用树链剖分的做法，这篇题解对你写这个东西没什么启发性。树剖的做法就是把子树流水的操作动态维护，转成一个类似子树和的东西，我没细想，可能有问题。）

赛时有一档比较特殊的部分分是所有 $n\ge 3$ 的点都连向 $2$，我们手动模拟这个网络流的过程。首先显然要把 $q$ 离线下来。网络流的问题既包括流很慢也包括**每次要重新建图**。这个我们怎么解决呢？我们考虑离线之后的情况：每条边动态加一个 $t_{\Delta}$。此时我们发现，通过一条边（不包括 $2$ 到 $1$ 的边）的水量是 $\min(c_i,m_it)$。有 $t$ 会改，那么我们考虑 $c_i\ge m_it$ 的条件，移项可得 $t\le \frac{c_i}{m_i}$，此时通过维护改变就可以轻松做出这档部分分（注意手动统计 $2$ 到 $1$ 之中 $2$ 本身的贡献）。

经过暴力和特殊数据的分析，我们发现：改变 $t$ 的本质是给边权乘上一个系数，然后 $t$ 的改变如果超过一个阈值 $\frac{c_i}{m_i}$ 那么就会开始产出贡献。但注意，我们刚刚分析出来的结论**只针对于特殊数据**，那么这个东西是否适用于一般情况？貌似不受用，我们需要找到一个可以通用的做法。首先，给边权乘上系数这一点昨天的模拟赛可以告诉我们：**要把大范围改动的范围转化**。那么我们直接舍去时间，考虑**全局满** $c_i=+\infty$ 的时候可以有什么东西。

显然，此时流动一定是恒定的（网络流总流量为 $0$），所以此时我们一个点一定会有一个定值 $p_i$ 表示每个点单位时间的改变流量。如果使用这个对答案进行贡献那么直接 $\times t$ 并对 $c$ 取 $\min$ 也能得到一个结果，非常类似刚刚的阈值，唯一的区别是**增加了子树贡献**。同理你可以发现这个东西如果没有子树贡献那么本质就等于 $m_i$，那么我们就把刚刚的那个式子重新推导回了一般形式。

为了和阈值的式子保持接近，这里我们 $p_i$ 的计算公式是：$p_i=m_i-\sum_{j\in son_i}m_j$。然后我们考虑这个特殊数据的做法：关于阈值排序，然后贪心做。这个做法能不能推广到整题呢？其实是可以的。在所有 $p_i>0$ 的中，$\lfloor \frac{c_i}{p_i} \rfloor$ 越小越先流空。此时你发现这个点之后就不会有东西停留了（边永远流不满，也就是只能取到 $p_it$ 而不是 $c_i$ 的情况），本质可以当作这个点直接没了，和父节点进行合并。之后我们考虑一样的方法维护流空，$t$ 也是一样的排序后处理，每一次一个节点流空，合并到父节点并更新父节点的新 $c_i$ 和新 $p_i$，最后答案的求解，就是 $c_1-p_1t$，含义就是全部流水减去目前减少之速度。

那我们考虑如何具体维护。操作过程和部分分基本一致，合并的话就可以使用并查集来做。当然合并之后会取出一个新的 $(c_i,p_i)$ 对，那么取最小值这个部分可以用优先队列来做（每次记录比值即可）。之后合并即可。代码见下。

感觉是我做过的最好的贪心题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ld long double
#define fi first
#define se second
const int N=3e5+10;
const ll inf=1e18;
int n,q,fat[N]; ll c[N],w[N];
namespace dinic{
	int tot=1,hd[N],now[N],s,t; ll dep[N];
	struct E{ int to,nxt; ll w; } e[N<<1];
	void A(int u,int v,ll w){ e[++tot]={v,hd[u],w}; hd[u]=tot; }
	void add(int u,int v,ll w){ A(u,v,w); A(v,u,0); }
	bool islinked(int s,int t){
		for(int i=s;i<=t;i++) dep[i]=inf;
		queue<int>q; q.push(s); dep[s]=0; now[s]=hd[s]; 
		while(q.size()){
			int p=q.front(); q.pop();
			for(int i=hd[p];i>0;i=e[i].nxt){
				int v=e[i].to; ll w=e[i].w;
				if(w>0&&dep[v]==inf){
					dep[v]=dep[p]+1; now[v]=hd[v]; q.push(v);
					if(v==t) return 1;
				}
			}
		}
		return 0;
	}
	ll dfs(int p,int t,ll flow){
		if(p==t) return flow;
		ll nowf=0, cost;
		for(int i=now[p];i>0&&flow>0;i=e[i].nxt){
			int v=e[i].to; ll w=e[i].w; now[p]=i;
			if(w>0&&(dep[v]==dep[p]+1)){
				cost=dfs(v,t,min(flow,w));
				if(!cost) dep[v]=inf;
				e[i].w-=cost, e[i^1].w+=cost;
				nowf+=cost, flow-=cost;
			}
		}
		return nowf;
	}
	ll dinic(){
		ll ans=0;
		while(islinked(s,t)) ans+=dfs(s,t,inf);
		return ans;
	}
	void buildmap(ll v){
		add(1,t,inf);
		for(int i=2;i<=n;i++) add(s,i,c[i]);
		for(int i=2;i<=n;i++) add(i,fat[i],v*w[i]);
		return;
	}
	void reset(){
		for(int i=s;i<=t;i++) dep[i]=inf;
		tot=1; for(int i=s;i<=t;i++) hd[i]=now[i]=0;
		return;
	}
}
bool subtask_8_10;
namespace sol_8_10{
	pair<ll,int> qrs[N];
	ll ans[N],suw; pair<ll,int>rate[N];
	ll ce(ll x,ll y){
		if(x%y==0) return x/y;
		return x/y+1;
	}
	void main(){
		suw=0;
		for(int i=3;i<=n;i++) rate[i].fi=ce(c[i],w[i]), rate[i].se=i, suw+=w[i];
		rate[n+1].fi=1e18;
		sort(rate+3,rate+n+1);
		for(int i=1;i<=q;i++) cin>>qrs[i].fi, qrs[i].se=i;
		sort(qrs+1,qrs+q+1);
		ll su=0;
		for(int i=1,j=3;i<=q;i++){
			while(qrs[i].fi>=rate[j].fi){
				suw-=w[rate[j].se];
				su+=c[rate[j].se];
				++j;
			}
			ans[qrs[i].se]=min(suw*qrs[i].fi+su+min(w[2]*qrs[i].fi,c[2]),qrs[i].fi*w[2]);
		}
		for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
		return;
	}
}
namespace sol{
	struct rate{ ll r; int i; };
	struct qrys{ ll t; int i; } qr[N];
	bool operator<(rate x,rate y){ return x.r>y.r; }
	bool operator<(qrys x,qrys y){ return x.t<y.t; }
	ll p[N],ans[N]; int fa[N];
	priority_queue<rate>pq;
	int find(int x){ return x==fa[x]?x:fa[x]=find(fa[x]); }
	bool join(int u,int v){
		u=find(u), v=find(v);
		if(u^v) fa[u]=v;
		return u^v;
	}
	void main(){
		for(int i=1;i<=n;i++)
			p[i]+=w[i], p[fat[i]]-=w[i], fa[i]=i;
		for(int i=1;i<=q;i++) cin>>qr[i].t, qr[i].i=i;
		sort(qr+1,qr+q+1);
		for(int i=2;i<=n;i++)
			if(p[i]>0) pq.push({c[i]/p[i],i});
		for(int i=1;i<=q;i++){
			while(pq.size()&&pq.top().r<qr[i].t){ // these node are empty, can del
				int x=pq.top().i; pq.pop();
				if(join(x,fat[x])){
					int z=find(x);
					c[z]+=c[x]; // merge c
					p[z]+=p[x]; // merge p
					if(p[z]>0) pq.push({c[z]/p[z],z});
				}
			}
			ans[qr[i].i]=c[1]-p[1]*qr[i].t;
		}
		for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
		return;
	}
}
int main(){
	freopen("farmland.in","r",stdin);
	freopen("farmland.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q; subtask_8_10=1;
	for(int i=2;i<=n;i++)
		cin>>fat[i]>>c[i]>>w[i], 
		subtask_8_10&=(i==2?(fat[i]==1):(fat[i]==2));
	if(n<=200&&q<=200){
		dinic::s=0, dinic::t=n+1;
		while(q--){
			ll T; cin>>T; dinic::reset();
			dinic::buildmap(T); 
			cout<<dinic::dinic()<<"\n";
		}
		return 0;
	}else if(subtask_8_10){
		sol_8_10::main();
		return 0;
	}else sol::main();
	return 0;
}
```
