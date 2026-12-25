### 结论 1（easy）

对于这种黑白点问题，我们不难发现其中的规律：**不管对哪些边进行操作，黑点和白点的奇偶性是不会变的**。对于一条边 $(x,y)$：

- 若 $x,y$ 同色，则其对应颜色的节点数减少 $2$，相反的颜色则增加 $2$，奇偶不变。

- 若 $x,y$ 异色，则一次操作就相当于两者的颜色互换，黑点和白点数量都不变。

因此对于一张连通图 $G=(V,E)$，如果 $G$ 中黑点的个数为奇数，则无论怎么操作，其数量一定会是奇数，不可能变成 $0$。相反，则可以对照上述两种情况，控制黑点数量，最终减少至 $0$，是**一定可以实现的**。

怎么证明？可以先考虑**一次次地选边**进行操作：

- 先保证 $G$ 中一定有白点（若初始时没有白点，则可以对一条连接两个黑点的边进行操作），那么此时一定存在一条边连接一黑一白。

- 根据上面的操作规律，对异色边的操作就等价于**交换颜色**。有了白点作为媒介，我们可以将黑点堆积到一块，并操作连接两个黑点的边。有了黑点是偶数的前提，我们完全可以保证解法可行！

但是题目是选完边之后直接操作，和上面思路不符？不存在，我们可以考虑 $G$ 中每条边在上述过程中被操作的次数的奇偶性，因为偶数次操作等价于不操作，奇数次操作等价于一次操作。这样就可以进行转换了。

### 结论 2（easy）

对于一张**连通图** $G=(V,E)$，若其中黑点个数为偶数，且 $G$ 是一棵树，则操作方案数为 $1$。

证明比较简单，有了结论 1 的铺垫，我们保证了合法方案的存在性。那么我们可以先从叶子节点出发，一步步往根节点进行操作就行了。

### 结论 3（moderate）

对于一张**连通图** $G=(V,E)$，若其中黑点个数为偶数，则操作方案数为 $2^{|E|-|V|+1}$。

证明：

- 先选择 $G$ 的一颗生成树，则其边数为 $|V|-1$。

- 对于剩余的 $|E|-|V|+1$ 条边，我们任意进行操作，即有 $2^{|E|-|V|+1}$ 种可能。

- 根据结论 1 可知，即使前面已经操作了某些非树边，生成树中的黑点数量仍然是偶数。由结论 2 可知生成树内的方案数为 $1$。

- 总的方案数就是 $2^{|E|-|V|+1}\times 1=2^{|E|-|V|+1}$。

看似简短，实际上还真的挺难想到的。。。难点所在了属于是。

### 总论

对于一张无向图 $G=(V,E)$，不保证连通。设其包含 $cnt$ 个连通块 $G_i=(V_i,E_i)$。

- 若 $\exists i\in[1,cnt]$，$G_i$ 中的黑点个数为奇数，则合法方案数为 $0$。

- 否则，将 $cnt$ 个连通块的答案乘起来，有：

$$\large{res=\prod_{i=1}^{cnt}2^{|E_i|-|V_i|+1}=2^{\sum_{i=1}^{cnt}(|E_i|-|V_i|+1)}}=2^{|E|-|V|+cnt}$$

### 实现

由总论可知，答案只和当前图中的边数，点数，连通块数目有关。因此对于每一个点 $x$，求出其度数 $d_x$，然后我们轻松求出删掉 $x$ 后的边数为 $m-d_x$，点数为 $n-1$。而对于连通块数目，可以考虑建立**圆方树**，$x$ 在圆方树上的度数即为删掉他之后，**其所在连通块变成的连通块数目**（不是变化量！）。当然，我们还需要注意删点之后，是否生成了黑点数为奇数的连通块，DP 判一下就行了。然后就很好求了，代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=2e5+5;
const int MOD=1e9+7;
void read(int &x)
{
	x=0;
	short flag=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')	flag=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	x*=flag;
}
int qpow(int x,int y)
{
	int res=1;
	while(y)
	{
		if(y&1)	res=1ll*res*x%MOD;
		x=1ll*x*x%MOD;
		y>>=1;
	}
	return res;
}
int n,m,du[MAXN],d2[MAXN];
int head[MAXN],nxt[MAXN<<1],to[MAXN<<1],tot;
void add(int x,int y)
{
	if(x<y)	d2[x]++,d2[y]++;
	to[++tot]=y;
	nxt[tot]=head[x];
	head[x]=tot;
}
vector<int> vec[MAXN];
int dfn[MAXN],low[MAXN],vis[MAXN];
int stk[MAXN],cnt,sumdfs;
int rt[MAXN],siz,bel[MAXN];
char s[MAXN];
void tarjan(int x)
{
	dfn[x]=low[x]=++sumdfs,stk[++cnt]=x,vis[x]=1,bel[x]=rt[siz];
	int len=vec[x].size();
	for(int i=0;i<len;i++)
	{
		int v=vec[x][i];
		if(!dfn[v])
		{
			tarjan(v);
			low[x]=min(low[x],low[v]);
			if(low[v]==dfn[x])
			{
				m++,add(x,m),add(m,x);
				while(stk[cnt]!=v)	add(stk[cnt],m),add(m,stk[cnt]),cnt--;
				cnt--,add(v,m),add(m,v);
			}
		}
		else	low[x]=min(low[x],dfn[v]);
	}
}
int dp[MAXN],F[MAXN];
void dfs(int x,int fa)
{
	F[x]=fa;
	if(x<=n)	dp[x]=s[x]-'0';
	for(int i=head[x];i;i=nxt[i])
	{
		if(to[i]==fa)	continue;
		dfs(to[i],x);
		dp[x]+=dp[to[i]];
	}
}
int main()
{
	int T;
	read(T);
	while(T--)
	{
		cnt=sumdfs=tot=siz=0;
		read(n),read(m);
		int pt=m;
		for(int i=1;i<=n;i++)	vec[i].clear();
		for(int i=1;i<=n*2;i++)	du[i]=dp[i]=head[i]=low[i]=dfn[i]=rt[i]=bel[i]=d2[i]=vis[i]=0;
		while(m--)
		{
			int x,y;
			read(x),read(y);
			vec[x].push_back(y),vec[y].push_back(x);
			du[x]++,du[y]++;
		}
		for(int i=1;i<=n;i++)	cin>>s[i];
		m=n;
		int flag=0;
		for(int i=1;i<=n;i++)
		{
			if(!vis[i])	rt[++siz]=i,tarjan(i),dfs(i,0),flag+=(dp[i]&1);
		}
		m=pt;
		if(!flag)	cout<<qpow(2,m-n+siz)<<" ";
		else	cout<<"0 ";
		for(int i=1;i<=n;i++)
		{
			if(s[i]=='1'&&flag==1&&(dp[bel[i]]&1)||s[i]=='0')
			{
				int t=0;
				for(int j=head[i];j;j=nxt[j])
				{
					if(to[j]==F[i])	continue;
					t|=(dp[to[j]]&1);
				}
				t|=((dp[bel[i]]-dp[i])&1);
				if(!t&&(s[i]=='1'||!flag))	cout<<qpow(2,(m-du[i])-(n-1)+(siz+d2[i]-1))<<" ";
				else	cout<<"0 ";
			}
			else	cout<<"0 ";
		}
		puts("");
	}
    return 0;
}
/*
1
15 10
6 11
8 15
9 11
6 14
2 14
7 15
2 11
3 15
10 12
2 6
001000010000010

3 8 14 
*/ 
```
