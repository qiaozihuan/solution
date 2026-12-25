你是一位被 cco 创飞的 oier，转生到异世界做任务。
### 题意
这位~~比起泡面更~~喜欢吃涮涮锅的音乐家 K 在 $n(1 \le n \le 5 \times 10^5)$ 天内根据以下方式制作出数组 $R$：
- 到达一家知道的店。
- 从这家店知道其他店，将这一天（第 $i$ 天）新知道店的数量设为 $R_i$。

现在另一个人 H 给了一个数组 $B$，K 让你给出所有可能 $k$ 的数量与和,满足 $B$ 每一项循环左移位 $k$ 项后是否是可能的 $R$ 数组。

K 特别闲，所以每次会交换 $B$ 的两种元素再额外问你 $q$ 次。  
K 特别急，所以问了你最多 $5 \times 10^5$ 次问题。
### 思路
#### 暴力
你先开始思考没有交换的情况，毕竟这能拿 $20$ 分：  
显然到哪家店是没啥用的，只要保证前 $n-1$ 天能知道其他店就可以了。  
问题就转化为将 $B$ 每一位减一循环左移 $k$ 位后满足前 $n-1$ 位前缀和均不小于 $0$，那么我们断环为链，枚举左端点，用线段树快速查找前缀和最小值比较即可判断。  
#### 正解
作为想象学竞赛选手，你想在暴力上改进，你考虑**区间开头**从 $i-1$ 到 $i$ 整个区间的变化，此时等价于以下操作： 
- 对于 $i$ 到 $i+n-2$ 的点，区间的每个前缀和相当于加上 $Q_{i-2}$ 减去 $Q_{i-1}$。
- 对于 $i+n-1$ 的点，相当于将 $Q_n+Q_{i-1}$ 加入区间（但此时不在判断合法的范围）

那么，你观察到我们希望 $Q_{i-1}$ 越小越好，因为 $Q_{i-1}$ 减的越多，区间每个前缀和肯定是更大的，并且，对于多个相同的最小值，我们选最左的，显然这是容易证明这是唯一且正确的。

你凭借用线段树维护一段长 $10^5$ 米的颜色段经验，选择维护前缀和，修改用区间求和，询问用全局最小，就简单的写出了这道题。
### 代码
```
#include <bits/stdc++.h>
using namespace std;
#define ll long long


namespace acac
{

	inline ll read()
	{
		ll ans=0,fh=1;
		char ch=getchar();
		while(ch<'0'||ch>'9')
		{
			if(ch=='-')fh=-1;
			ch=getchar();
		}
		while(ch>='0'&&ch<='9')
		{
			ans=ans*10+ch-'0';
			ch=getchar();
		}
		return ans*fh;
	}
	int A[1000010];
	ll Q[1000010];
	
	int tree[4000010][3];
	
	void pu(int u)
	{
		tree[u][0]=min(tree[2*u][0],tree[2*u+1][0]);
		if(tree[2*u][0]<=tree[2*u+1][0])tree[u][2]=tree[2*u][2];
		else tree[u][2]=tree[2*u+1][2];
	}
	
	void pd(int u)
	{
		if(tree[u][1])
		{
			tree[2*u][1]+=tree[u][1];
			tree[2*u+1][1]+=tree[u][1];
			tree[2*u][0]+=tree[u][1];
			tree[2*u+1][0]+=tree[u][1];
			tree[u][1]=0;
		}
	}
	
	void build(int u,int l,int r)
	{
		if(l==r)
		{
			tree[u][0]=Q[l];
			tree[u][2]=l;
			return ;
		}
		int mid=(l+r)>>1;
		build(2*u,l,mid);
		build(2*u+1,mid+1,r);
		pu(u);
	}
	
	void c(int u,int l,int r,int L,int R,int v)
	{
		if(L>R||L>r||l>R)return ;
		if(L<=l&&R>=r)
		{
			tree[u][0]+=v;
			tree[u][1]+=v;
			return ;
		}
		pd(u);
		int mid=(l+r)>>1;
		c(2*u,l,mid,L,R,v);
		c(2*u+1,mid+1,r,L,R,v);
		pu(u);
	}
	ll qr(int u,int l,int r,int L,int R)
	{
		if(L>R||L>r||l>R)return 1e18;
		if(L<=l&&R>=r)return tree[u][0];
		pd(u);
		int mid=(l+r)>>1;
		return min(qr(2*u,l,mid,L,R),qr(2*u+1,mid+1,r,L,R));
	}
	int n,m;
	void solve()
	{
		int w=tree[1][2];//得到i-1
		if(A[w]!=-1)cout<<"0 0\n";//i+n-1必须为-1
		else cout<<1<<' '<<w%n<<'\n';
	}

	int main()
	{
		n=read(),m=read();
		for(int i=1;i<=n;i++)
		{
			A[i]=A[i+n]=read()-1;
		}
		for(int i=1;i<=n;i++)
		{
			Q[i]=Q[i-1]+A[i];
		//	cout<<Q[i]<<' ';
		}
		if(Q[n]!=-1)
		{
			cout<<"0 0\n";
			for(int i=1;i<=m;i++)
			{
				cout<<"0 0\n";
			}
			
			return 0;
		}
		build(1,1,n);
		solve();
		for(int i=1;i<=m;i++)
		{
			int a=read()+1,b=read()+1;
			if(a>b)swap(a,b);
			int cz=A[b]-A[a];
			c(1,1,n,a,b-1,cz);
			swap(A[b],A[a]);
			solve();
		}
		return 0;
	}
 }
int main()
{
	acac::main();
	return 0;
}

```
