## 题意：

每次操作使前一半数与后一半数，以开头大小依次排序得到新序列。

多次询问操作变幻多次后某位置上的数是什么上的数是多少。

## 题解：

首先让我们来观察一下数据范围，发现 $1 \leq n \leq 2 \times 10^5,0 \leq t \leq 10^9$。

一眼看过去一头雾水，我们先来解决 $t$ 的问题。

### 引理：一个序列至多洗牌 $n$ 次，便不会再变化。

分析题目发现，洗牌相当于两个无序集合的归并排序。

每次会使其顺序按其方式逐渐有序，每次变化，$n$ 次后一定不再变化。

但暴力修改时间依旧不对，我们继续分析性质。

### 推论：两个无序序列的归并排序，相当于前缀最值数组的排序。

这个结论非常有意思，我们样例 $3$ 为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/m3g2ea8a.png)

可以观察到每一次移动的都是一段连续区间，看其有何性质。

![](https://cdn.luogu.com.cn/upload/image_hosting/bpvpsmnk.png)

这是前缀最值的图，可以发现与以 $\frac{n}{2}+1$ 为起点分开重排是一致的且其余地方不受影响。

可以这么理解，以开头排序，不管后面多小都要在开头的后面，一个数影响其序列相对顺序的范围便是他作为前缀最值的范围，且其他数比他小一定一起（连续）放进去。

#### 将其转为前缀最值数组我们能得到两点性质：

* 当前变幻后序列（前缀最值递增）的相对位置与从小到大的前缀最值排序一样（在序列中的位置可以推出)。

* 前缀最值相同的一段，在原序列中同样是连续的。

## 简述：

用权值线段树等数据结构，维护每个前缀最值长度。

### 查询：

这样我们就可以找到寻找位置 $pos$ 在前缀最值数组的权值 $val$，记录差值，用 $val$ 在原序列中的位置加上差值得到查询值的位置。

### 修改：

初始化当前数影响范围（ST 表/单调栈）。

找到 $\frac{n}{2}+1$ 所属的区间切割。

暴力将后面一段计算长度，插入数据结构中。

### 时间复杂度：

势能分析一下：$n\log n$。

## 代码：

#### 这里我使用的是权值平衡树。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 500005
random_device R;
mt19937 G(R());
int rd(int l,int r)
{
	return uniform_int_distribution<int>(l,r)(G);
}
namespace lzz
{
	
	int n,m;
	int root;
	int a[N];
	int stk[N],top;
	//使用权值平衡树 
	//每个权值维护长度 
	int L[N],R[N];
	struct treap
	{
		int val;
		int len;
		int ls,rs;
		int prior;
		int sum;//区间长度总和 
	}tree[N];
	void pushup(int u)
	{
		tree[u].sum=tree[tree[u].ls].sum+tree[tree[u].rs].sum+tree[u].len;
	}
	void split_val(int u,int &l,int &r,int val)
	{
		if(!u)
		{
			l=r=0;
			return ;
		}
		if(tree[u].val<=val)
		{
			l=u;
			split_val(tree[u].rs,tree[l].rs,r,val);
		}
		else
		{
			r=u;
			split_val(tree[u].ls,l,tree[r].ls,val);
		}
		pushup(u);
	}
	int merge(int u,int v)
	{
		if(!u||!v)return u|v;
		if(tree[u].prior<=tree[v].prior)
		{
			tree[u].rs=merge(tree[u].rs,v);
			pushup(u);
			return u;
		}
		else
		{
			tree[v].ls=merge(u,tree[v].ls);
			pushup(v);
			return v;
		}
	}
	int cnt;
	int new_node(int val,int len)
	{
		tree[++cnt].val=val;
		tree[cnt].len=len;
		tree[cnt].prior=rd(1,1e9);
		return cnt;
	}
	void insert(int val,int len)
	{
		int a=0,b=0;
		split_val(root,a,b,val-1);
		root=merge(merge(a,new_node(val,len)),b);
	}
	struct get
	{
		int val,dlt;//权值于其距离开头之差 
	};
	get find(int u,int size)//找到这个位置的权,与距离差 
	{
		if(!u)return get({0,0});
		if(tree[tree[u].ls].sum+tree[u].len<size)
		{
			return find(tree[u].rs,size-tree[tree[u].ls].sum-tree[u].len);
		}
		else if(tree[tree[u].ls].sum>=size)return find(tree[u].ls,size);
		else return get({tree[u].val,size-tree[tree[u].ls].sum-1}); 
	}
	int get_size(int val)
	{
		int a=0,b=0,c=0,d=0;
		split_val(root,a,b,val-1);
		split_val(b,c,d,val);
		int len=tree[c].len;
		root=merge(a,merge(c,d));
		return len; 
	}
	int get_num(int val)//找下标 
	{
		int a=0,b=0,c=0,d=0;
		split_val(root,a,b,val-1);
		split_val(b,c,d,val);
		int x=c;
		root=merge(a,merge(c,d));
		return x; 
	}
	void del(int val)
	{
		int a=0,b=0,c=0,d=0;
		split_val(root,a,b,val-1);
		split_val(b,c,d,val);
		root=merge(a,d);
	}
	void change(int val,int len)
	{
		int a=0,b=0,c=0,d=0;
		split_val(root,a,b,val-1);
		split_val(b,c,d,val);
		tree[c].len=len;
		pushup(c);
		root=merge(a,merge(c,d));
	}
	void print(int u)
	{
		if(!u)return ;
		print(tree[u].ls);
		cout<<"##"<<tree[u].val<<" "<<tree[u].len<<endl;
		print(tree[u].rs);
	}
	void check()
	{
		cout<<"**"<<endl;
		print(root);
	}
	int pos[N];
	int ans[2*N];
	int kth[N];//在原序列排名多少 
	vector<pair<int,int> >q[N];
	int main()
	{
		scanf("%d%d",&n,&m);
		for(int i=1;i<=n;i++)
		{
			scanf("%d",&a[i]);
			pos[a[i]]=i;
		}
		a[n+1]=n+1;
		stk[++top]=n+1;//边界 
		for(int i=n;i>=1;i--)//找到后面第一个大于他的 
		{
			while(top&&a[stk[top]]<a[i])top--;
			R[i]=stk[top]-1,L[i]=i;
			stk[++top]=i;
		}
		for(int i=1;i<=n;i++)
		{
			if(L[i]<=R[i])
			{
				insert(a[i],R[i]-L[i]+1);
			}else insert(a[i],0);
			for(int j=i+1;j<=R[i];j++)insert(a[j],0);
			i=R[i];
		}
		for(int i=1;i<=m;i++)
		{
			int t,x;
			scanf("%d%d",&t,&x);
			if(t>n)t=n;
			q[t].push_back({i,x});
		}
		for(int i=0;i<=n;i++)//总变化次数最多n次 
		{
		//	check();
			for(int j=0;j<q[i].size();j++)
			{
				get now=find(root,q[i][j].second);
				ans[q[i][j].first]=a[pos[now.val]+now.dlt];
			}
			int mid=n/2+1;
			get now=find(root,mid);//找到区间 
			int r=pos[now.val]+(get_size(now.val))-1;
			change(now.val,now.dlt);//切割
			int x=pos[now.val]+now.dlt;//需要改的区间开头 
			while(x<=r)//重新获取序列前缀最值 
			{
				int len=min(r,R[x])-x+1; 
				change(a[x],len);
				x=R[x]+1;
			} 
		}
		for(int i=1;i<=m;i++)
		{
			printf("%d\n",ans[i]);
		}
		return 0;
	}
}
int main()
{
	return lzz::main();
}
```
