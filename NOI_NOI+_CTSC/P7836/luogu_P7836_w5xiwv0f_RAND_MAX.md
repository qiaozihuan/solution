很厉害的题啊。

下文中我们将题目中的 $x$ 记为 $m$。

首先找点性质。你发现由于每种只算一个，那么你显然每次采集之后每种丢到最多一个。又联想到比较小的 $m$ 范围，很难不想到进行状压。具体地，我们设 $f_S$ 表示集合 $S$ 能否被取到，答案即为 $\max\limits_{f_S=1}\sum\limits_{i\in S}a_i$。

考虑暴力转移，我们设 $S_i,sum_i$ 分别表示第 $i$ 个采集点代表的集合与食材数量和。那么对于每一个满足题目条件即 $f_j=1,sum_i+\operatorname{popcount}(j)\le v$ 的集合 $j$，有转移 $f_{S_i|j}\leftarrow 1$。

我们又发现若是某个 $f_S=1$，由于我们可以进行丢弃操作，所以 $S$ 的每个子集均是合法的，故每次转移后我们还需进行一次高维后缀和处理这种情况。于是这样复杂度是 $O(nm2^m)$，可以通过 sub1。

我们发现 sub2 和 sub3 两个数据范围有点矛盾，很难不想到需要我们实现两种不同复杂度的算法。于是我们分 sub 考虑。

对于 sub3，我们考虑优化 sub1 做法。上述做法的瓶颈在于处理子集。但我们注意到每个集合 $S$ 至多从 0 变成 1 一次。于是考虑只在每个集合第一次变成 1 的时候贡献给他的子集，递归处理到某个已经是 1 的子集停止。这样均摊总复杂度是 $O(m2^m)$。同时你发现上述做法枚举的 $j$ 并不是最优的，你考虑只枚举满足 $j \cap S_i=\empty$ 的集合 $j$，即枚举 $S_i$ 补集的子集。这样可以在常数上进行优化，总时间复杂度 $O(n2^m)$，完全可以通过 sub3。

考虑 sub2。我们注意到至多有 $2^m=2^{14}=16384$ 种不同的 $S_i$，考虑如何利用这个性质。sub3 做法的瓶颈在于对于每一个采集点，都要做一遍枚举子集。我们思考一个合法的转移长什么样。显然需要满足 $f_j=1,j\cap S_i=\empty,sum_i+\operatorname{popcount}(j)\le v$。且对于合法的 $(j,i)$ 对，转移一次与转移多次没有差别，因为转移是赋值而不是累加。于是我们考虑预处理 $j$ 是哪些集合补集的子集，记为 $g_j$。在 $f_j$ 由 0 变成 1 时加入在集合 $g_j$ 内集合的待转移队列。由于有一个 $\operatorname{popcount}(j)$ 的限制，所以需要使用优先队列，以便转移一段 $\operatorname{popcount}(j)$ 的前缀。于是我们成功将时间复杂度均摊到每个集合上，与巨大的 $n$ 关系并不是很大。总时间复杂度为 $O(3^m)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define int long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=gc();
	while(c>'9'||c<'0'){if(c=='-') f=-1;c=gc();}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
	return x*f;
}
void write(int x,char xx)
{
	static int st[35],top=0;
	if(x<0){x=-x;putchar('-');}
	do
	{
		st[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 1000010
#define M 20
#define pcnt __builtin_popcountll
#define lb(x) (x&-x)
int n,V,m,a[M],s[1<<M],cnt[M],U,lg[1<<M],ans;
bitset<1<<M>f;
bool cmp(int x,int y){return pcnt(x)>pcnt(y);}
namespace sub1
{
	void upd(int x)
	{
		if(f[x]==1) return;
		f[x]=1;
		for(int i=0;i<m;i++) if(x>>i&1) upd(x^(1<<i));
	}
	void mian()
	{
		f[0]=1;
		for(int i=1;i<=n;i++)
		{
			int S=0,sum=0;
			for(int j=1;j<=m;j++) cnt[j]=R,sum+=cnt[j],S|=(cnt[j]?(1<<j-1):0);
			for(int j=((U-1)^S);;j=((U-1)^S)&(j-1)) 
			{
				if(f[j]&&pcnt(j)+sum<=V) upd(S|j);
				if(!j) break;
			}
		}
	}
}
namespace sub2
{
	#define O 16
	vector<int>v[1<<M];
	struct node{int x;};
	bool operator<(node x,node y){return pcnt(x.x)>pcnt(y.x);}
	priority_queue<node>Q[1<<O];
	void upd(int x)
	{
		if(f[x]==1) return;
		f[x]=1;
		for(int i=0;i<m;i++) if(x>>i&1) upd(x^(1<<i));
		node X;X.x=x;
		for(int i:v[x]) Q[i].push(X);
	}
	void mian()
	{
		for(int i=0;i<U;i++) 
		{
			for(int j=((U-1)^i);;j=((U-1)^i)&(j-1)) 
			{
				v[j].pb(i);
				if(!j) break;
			}
		}
		upd(0);
		for(int i=1;i<=n;i++)
		{
			int S=0,sum=0;
			for(int j=1;j<=m;j++) cnt[j]=R,sum+=cnt[j],S|=(cnt[j]?(1<<j-1):0);
			while(Q[S].size())
			{
				auto[u]=Q[S].top();
				if(pcnt(u)+sum>V) break;
				Q[S].pop();
				if(f[u]) upd(S|u);
			}
		}
	}
	#undef O
}
void solve()
{
	n=R,V=R,m=R,U=(1<<m),lg[1]=0;
	for(int i=1;i<=m;i++) a[i]=R;
	for(int i=2;i<U;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<U;i++) s[i]=s[i^lb(i)]+a[lg[lb(i)]+1];
	if(n<=2000) sub1::mian();
	else sub2::mian();
	for(int i=0;i<U;i++) if(f[i]) ans=max(ans,s[i]);
	write(ans,'\n');
}
int T=1;
signed main()
{
//	T=R;
	while(T--) solve();
	return 0;
}

```
