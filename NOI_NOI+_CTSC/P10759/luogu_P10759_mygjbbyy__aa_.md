## 思路
有依赖考虑建树，没有依赖的就加个虚点不影响答案。

这种题我首先想到的是分一些组出来，我们肯定要选那些能让我们赚钱的点，所以让每组的净利润为正数，因为任何时候我们都不能裤衩子都亏得不剩，每组还会有个限制条件就是在把这组任务做完之前我们还要有一定的启动资金。

容易想到计算答案时，我们就把所有当前依赖任务做完的，按启动资金为关键字丢进小根堆里，做完一组后就把依赖这一组的那些组加进去，显然是正确的。

思考具体怎么做。

我们可以从叶子开始贪心，记录：

$f_x$：在节点 $x$ 的子树中选上 $x$ 和保证赚钱的情况下能得到的最小启动资金要求。

于是我们有个暴力做法就是对每个子树跑一遍类似计算答案的算法，时间复杂度 $O(n^2 \log n)$。

:::info[具体做法]
我们记录当前剩余钱 $now$，对于堆顶节点 $y$，有以下几种情况。

1. 如果 $f_y \leq now$，那么我们的启动资金就是足够的，直接加入 $y$ 的子节点。
2. 如果 $f_y > now$ 那说明我们的启动资金不够，让 $f_x$ 加上 $f_y - now$，把 $now$ 更新为 $f_y$。最后加入 $y$ 的子节点。

如果我们的 $now$ 在一个时刻大于 $f_x$ 就可以结束了，如果堆都弹完了说明这个子树必定亏钱 $f_x$ 设为 $\infty$。
:::

考虑如何优化，我们发现如果更新到子节点 $y$ 那么加上之前 $y$ 的子树内更新过的节点一定会更优，所以我们不必每一次把一整棵子树扫完，我们只需要把 $y$ 最终堆的状态和当前分组赚的钱 $g_y$ 记录一下。当祖先更新到 $y$ 时就把 $g_y$ 加进 $now$，要是还赚不了钱就合并 $x$ 和 $y$ 的堆，看看能不能在 $y$ 的子树里抠点钱出来。这里可以使用启发式合并当然你用其他的数据结构也行。

:::info[code&rec]
[rec](https://www.luogu.com.cn/record/295199194)。
```cpp
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>

using namespace std;
namespace IO {
	char buf[1<<20],*p1=buf,*p2=buf;
	inline char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++;}
	inline void read(int &x){
		x=0;char c=gc();
		while(c<'0'||c>'9')c=gc();
		while(c>='0'&&c<='9')x=x*10+(c-'0'),c=gc();
	}
	char obuf[1<<20];int p3=0;
	inline void flush(){fwrite(obuf,1,p3,stdout);p3=0;}
	inline void write(int x,bool tag){
		int stk[20],top=0;
		if(x==0)stk[++top]=0;
		while(x)stk[++top]=x%10,x/=10;
		while(top)obuf[p3++]=stk[top--]+'0';
		if(tag)obuf[p3++]='\n';
		else obuf[p3++]=' ';
		if(p3>=(1<<19))flush();
	}
}
using IO::read;
using IO::write;
constexpr int N=3e5+5,W=1e9,INF=2e18;
int n,s,bel[N],arr[N],tot,f[N],g[N];
vector<int >ve[N];
struct cmp{
	bool operator()(int a,int b){
		return f[a]>f[b];
	}
};
priority_queue<int ,vector<int >,cmp >pq[N];
void merge_heap(int a,int b){
	if(pq[a].size()<pq[b].size()){
		pq[a].swap(pq[b]);
	}
	while(pq[b].empty()==0){
		pq[a].push(pq[b].top());
		pq[b].pop();
	}
}
void initialize(int x){
	f[x]=0;
	for(auto i:ve[x]){
		initialize(i);
	}
	int now=arr[x];
	
	
	for(auto i:ve[x]){
		if(f[i]!=INF)pq[x].push(i);
	}
	if(now>f[x]){
		g[x]=now-f[x];
		return ;
	}
	while(pq[x].empty()==0){
		int to=pq[x].top();
		pq[x].pop();
		if(now<f[to]){
			f[x]+=f[to]-now;
			now=f[to];
		}
		now+=g[to];
		merge_heap(x,to);
		if(now>f[x]){
			g[x]=now-f[x];
			return ;
		}
	}
	f[x]=INF;
}
void sol(){
	cin>>n>>s;
	for(int i=1;i<=n;++i){
		int f;
		cin>>arr[i]>>f;
		ve[f].push_back(i);
	}
	initialize(0);
	int st=s;
	int ans=s;
	priority_queue<int ,vector<int >,cmp >pq;
	if(f[0]!=INF)pq.push(0);
	while(pq.empty()==0&&s>=f[pq.top()]){
		int x=pq.top();
		pq.pop();
		s+=arr[x];
		ans=max(ans,s);
		for(auto i:ve[x]){
			if(f[i]!=INF){
				pq.push(i);
			}
		}
	}
	cout<<ans-st<<'\n';

}  

signed main(){
	//freopen("jobs.in","r",stdin);
	//freopen("jobs.out","w",stdout);
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int t=1;
	//cin>>t;
	//read(t);
	while(t--){
		sol();
	}
	return 0;
}
```

:::
