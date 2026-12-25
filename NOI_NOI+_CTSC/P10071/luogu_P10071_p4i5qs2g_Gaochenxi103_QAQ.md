突破口比较难想，很容易卡死在第一步。
## 做法
若所有边数量都为偶数，则一定可以构造出答案上界 $\lfloor \frac{\sum c_i}{3}\rfloor$。腰边找底边，腰边从大到小考虑，每次找最小的边。最后剩余边数一定不超过 $2$。

奇数数量的边中有一条边只能作为底边的边，而不考虑这些底边的匹配一定可以取到上界。所以考虑最大化包含只能作为底边的匹配，一条底边匹配一对腰边。长度为 $i$ 的底边可以和 $i\in[1,2j-1]$ 的 $j$ 匹配，长度为 $i$ 的腰边可以和 $[1,2i-1]$ 的底边匹配。

放到数轴上考虑，将长度为 $i$ 的腰边放在 $2i-1$，长度为 $i$ 的底边放在 $i$。这样在数轴上**底边和位置在自己之后的腰边匹配，腰边和在自己位置之前的底边匹配**。注意同一个位置的腰边在底边之后，方便处理可以数轴翻倍，奇数位置存底边偶数位置存腰边。

本质上这是一个括号匹配，将底边看做左括号，腰边看做右括号。最大化匹配就是最大化括号匹配。直接 $O(n)$ 贪心总复杂度 $O(nq)$。

计算出的结果为 $t$，表示最多可以组成 $t$ 的等腰三角形。它们的底都是数量为奇数的长度边。一个消耗了 $t$ 对腰边，剩下的腰边在自行完全匹配即可。若总共有 $p$ 对腰边，答案就是 $t+\lfloor \frac{2p-t}{3}\rfloor$。

::::warning[$O(nq)$ 核心示例]
```cpp
...
void add(int i)
{
	m+=(a[i]/2)*2;
	int l=i;
	f[(l-1)*2+1]+=a[i]%2;//底边
	int r=2*i-1;//[1,r]的边可以作为i的底 
	f[r*2]+=a[i]/2;//腰边
}
void del(int i)
{
	m-=(a[i]/2)*2;
	int l=i;
	f[(l-1)*2+1]-=a[i]%2;
	int r=2*i-1;
	f[r*2]-=a[i]/2;
}
...
signed main()
{
    ...
    del(l);
    a[l]+=d;
    add(l);
    for(int i=1;i<=4*n;i++)
    {
        if(i%2)cnt+=f[i];//左括号
        else
        {
            int t=min(cnt,f[i]);//和右括号匹配，贪心：能匹就匹
            cnt-=t;
            res+=t;
        }
    }
    cout<<res+(m-2*res)/3<<"\n";//这里 m=2p
    ...
}
```
::::

将这个括号匹配用线段树维护单点修改即可。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
int n,T,a[N],f[N*4]; 
int m=0;

struct Seg{
	struct info{
		int ans,l,r;
		void clear()
		{
			ans=l=r=0;
		}
	};
	struct S{
		int l,r;
		info data;
	}tree[N*4*4];
	inline info merge(info x,info y)
	{
		info res;
		res.ans=x.ans+y.ans;
		int cnt=min(x.l,y.r);
		res.ans+=cnt;
		x.l-=cnt;
		y.r-=cnt;
		res.l=x.l+y.l;
		res.r=x.r+y.r;
		return res;
	}
	void build(int root,int l,int r)
	{
		tree[root].l=l,tree[root].r=r;
		if(l==r)
		{
			tree[root].data.clear();
			if(l%2)tree[root].data.l=f[l];
			else tree[root].data.r=f[l];
			return ;
		}
		int mid=(l+r)/2;
		build(root*2,l,mid);
		build(root*2+1,mid+1,r);
		tree[root].data=merge(tree[root*2].data,tree[root*2+1].data);
	}
	void updata(int root,int p,int k)
	{
		if(tree[root].l==tree[root].r)
		{
			if(tree[root].l%2)tree[root].data.l+=k;
			else tree[root].data.r+=k;
			return ;
		}
		int mid=(tree[root].l+tree[root].r)/2;
		if(p<=mid)updata(root*2,p,k);
		else updata(root*2+1,p,k);
		tree[root].data=merge(tree[root*2].data,tree[root*2+1].data);
	}
}A;

void add(int i)
{
	m+=(a[i]/2)*2;
	int l=i;
	f[(l-1)*2+1]+=a[i]%2;
	A.updata(1,(l-1)*2+1,a[i]%2);
	int r=2*i-1;//[1,r]的边可以作为i的底 
	f[r*2]+=a[i]/2;
	A.updata(1,r*2,a[i]/2);
}
void del(int i)
{
	m-=(a[i]/2)*2;
	int l=i;
	f[(l-1)*2+1]-=a[i]%2;
	A.updata(1,(l-1)*2+1,-a[i]%2);
	int r=2*i-1;
	f[r*2]-=a[i]/2;
	A.updata(1,r*2,-a[i]/2);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>T;
	A.build(1,1,4*n);
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		add(i);
	}
	while(T--)
	{
		int l,d;cin>>l>>d;
		del(l);
		a[l]+=d;
		add(l);
		int res=A.tree[1].data.ans;
		cout<<res+(m-2*res)/3<<"\n";
	}
    return 0;
}
```
::::
