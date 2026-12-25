一天在某群里看到了**树上笛卡尔树**这个奇妙的玩意，故此写篇题解。

~~所以出题人怎么想到这奇妙玩意的~~
### 题意


给你一棵无根树，每个点 $i$ 有两个属性 $t_i,v_i$。

令 $f_{i,j}=[v_j \le v_x \le v_i]$，其中 $x$ 为路径上 $t_i$ 最小的点。

求 $\sum\limits_{i=1}^n\sum\limits_{j=1}^n f_{i,j}$。

## 思路
观察到特殊性质 B 有链，考虑此时该怎么做。

我们意外的发现满足笛卡尔树的性质，所以对于每个笛卡尔树上的 lca 直接统计答案即可。

又注意到特殊性质 A，发现此时直接线段树合并或树上启发式合并即可。

回到原题，现在我们要构造出这样的树：
- 对于一个点 $x$，$t_x$ 小于子树内所有 $t_i$。
- 对于一个点对 $a,b$，其在树上的 lca 也在原图路径。

我们先根据 $t_i$ 降序排序，对于每个 $i$ 所连的边，如果 $t_j>t_i$ 且不在一个连通块，就连一条边。最后将根设为 $t_i$ 最小的点。

对于第一个限制，因为总是由小的连大的，所以能保证正确性。  
对于第二个限制，我们注意到连通块只是连着自己的儿子与父亲,所以满足题目限制的点对一定会经过新树上的 lca。

在新树上做线段树合并即可。

## 代码
```
#include<bits/stdc++.h>
using namespace std;
#define int long long

namespace acac
{
	struct node
	{
		int t,v,id;
	}A[100010];
	
	bool cmp(node a,node b)
	{
		return a.t>b.t;
	}
	
	int ls[100010];
	map<int,int>mp;
	
	struct edge
	{
		int to,ne;
	}e[200010],e2[200010];
	int H[100010],H2[100010],T[100010];
	int cnt=0;
	//线段树
	void add(edge e[],int H[],int a,int b)
	{
	//	if(a<=b)cout<<a<<' '<<b<<endl;
		e[++cnt].to=b;
		e[cnt].ne=H[a];
		H[a]=cnt;
	}
	
	int tree[12800010][4],rt[100010],ys[100010];
	//sum,ls,rs
	int ds,n,tot,ans;
	
	void pu(int u)
	{
		tree[u][0]=tree[tree[u][1]][0]+tree[tree[u][2]][0];
	}
	
	void c(int &u,int l,int r,int w)
	{
		if(l>w||w>r)return ;
		if(!u)u=++ds;
		if(l==r)
		{
			tree[u][0]++;
			return ;
		}
		int mid=(l+r)>>1;
		c(tree[u][1],l,mid,w);
		c(tree[u][2],mid+1,r,w);
		pu(u);
	}
	
	int merge(int u,int u2,int l,int r)
	{
		if((!u)||(!u2))return u+u2;
		if(l==r)
		{
			tree[u][0]+=tree[u2][0];
			return u;
		}
		int mid=(l+r)>>1;
		tree[u][1]=merge(tree[u][1],tree[u2][1],l,mid);
		tree[u][2]=merge(tree[u][2],tree[u2][2],mid+1,r);
		pu(u);
		return u;
	}
	
	int q(int u,int l,int r,int L,int R)
	{
		if(!u||L>R||L>r||l>R)return 0;
		if(L<=l&&R>=r)return tree[u][0];
		int mid=(l+r)>>1;
		return q(tree[u][1],l,mid,L,R)+q(tree[u][2],mid+1,r,L,R);
	}
	//并查集
	int bcj[100010];
	int belong(int u)
	{
	//	cout<<u<<endl; 
		if(bcj[u]!=u)return bcj[u]=belong(bcj[u]);
		return u;
	}
	
	void build()
	{
//建树
		for(int i=1;i<=n;i++)
		{
			bcj[i]=i;
		}
		for(int i=1;i<=n;i++)
		{
			int u=A[i].id;
			T[u]=1;
//确定大小
		//	cout<<A[i].t<<endl;
			for(int j=H[u];j;j=e[j].ne)
			{
				int v=e[j].to;
				if(T[v])
				{
					int al=belong(u),bl=belong(v);
					if(al==bl)continue;//这句话也可以不加
					bcj[bl]=al;
					add(e2,H2,al,bl),add(e2,H2,bl,al);
				}
			}
		}
	}
	
	void dfs(int u,int fa)
	{
		int num=0;
		c(rt[u],1,tot,ys[u]);
		
		for(int i=H2[u];i;i=e2[i].ne)
		{
			int v=e2[i].to;
			if(v==fa)continue;
			dfs(v,u);
			num+=q(rt[u],1,tot,1,ys[u])*q(rt[v],1,tot,ys[u]+1,tot);//小于等于&大于
			num+=(q(rt[u],1,tot,1,tot)+q(rt[u],1,tot,ys[u],ys[u]))*q(rt[v],1,tot,ys[u],ys[u]);//不受限制（等于取两边）&等于
			num+=q(rt[u],1,tot,ys[u],tot)*q(rt[v],1,tot,1,ys[u]-1);//大于&小于
			
			rt[u]=merge(rt[u],rt[v],1,tot);
		}
		num++;
	//	cout<<u<<' '<<ys[u]<<' '<<num<<endl;
		ans+=num*u;
	}

	int main()
	{
		//n used
		scanf("%lld",&n);
		for(int i=1;i<=n;i++)
		{
			scanf("%lld",&A[i].t);
			A[i].id=i;
		}
		for(int i=1;i<=n;i++)
		{
			scanf("%lld",&A[i].v);
			ls[i]=A[i].v;
		}
		for(int i=1;i<n;i++)
		{
			int a,b;
			scanf("%lld%lld",&a,&b);
			add(e,H,a,b),add(e,H,b,a);
		}
		cnt=0;
		sort(ls+1,ls+1+n);
		for(int i=1;i<=n;i++)
		{
			if(ls[i]!=ls[i-1])++tot;
			mp[ls[i]]=tot;
			
		}
		for(int i=1;i<=n;i++)
		{
			A[i].v=mp[A[i].v];
			ys[i]=A[i].v;
		}
		sort(A+1,A+1+n,cmp);
	//	cout<<"H\n";
		build();
		dfs(A[n].id,0);
		cout<<ans;
		return 0;
	}
}
#undef int
int main()
{
	acac::main();
	return 0;
}
/*
6
1 3 4 5 2 6
19 1 9 8 1 1
1 2
1 3
2 4
2 5
3 6
*/
```
