你说的对，但是我在证明出结论后没时间写导致没过这道模考人均题，糖丸了。
## 思路
如果选手 $A$ 能战胜选手 $B$，选手 $B$ 能战胜选手 $C$，那么我们可以做局达成选手 $A$ 能战胜选手 $C$，这种类转递性的东西启示我们建图（下图中每一行代表一个场地）。  
![](https://cdn.luogu.com.cn/upload/image_hosting/7w4rk1q0.png)

我们发现这张图缩点后是一条链，询问就是问点 $X$ 是否在缩点后链开头对应的强连通分量上，这样就容易做到 $51$ 分。  

观察图，我们可以发现开始的连通分量上的点一定是三个序列的前缀 $[1,l]$，且三个序列前缀出现的数个数为 $l$。  
> 下界容易证明是 $l$。  
> 若存在一个数 $x$ 在该前缀出现但存在一个前缀不存在 $x$，那么我们可以把那个前缀拓展到 $x$ 的位置。

把每个人（数字）看成区间 $(l_i,r_i)$，等价于寻找最小 $m$，满足不存在 $l_i \le m<r_i$。  
这个东西简直太好做了，直接把左端点看成 $1$,右端点看成 $-1$，使用线段树二分寻找第一个前缀和为 $0$ 的点即可。

## 代码
码风可能很抽象
```
#include<iostream>
#include<algorithm>

using namespace std;
#define ll long long


namespace kanade
{
	ll read()
	{
		ll ans=0,fs=1;
		char ch=getchar();
		while(ch<'0'||ch>'9')
		{
			if(ch=='-')fs=-1;
			ch=getchar();
		}
		while(ch>='0'&&ch<='9')
		{
			ans=ans*10+ch-'0';
			ch=getchar();
		}
		return ans*fs;
	}
	
	int n,q;
	int pos[200010][4],rk[200010][4];
	int tree[800010][4];
  //minn,tag
	void ad(int u,int v)
	{
		tree[u][0]+=v;
		tree[u][1]+=v;
	}
	
	void pd(int u)
	{
		if(tree[u][1])
		{
			ad(2*u,tree[u][1]),ad(2*u+1,tree[u][1]);
			tree[u][1]=0;
		}
	}
	
	void pu(int u)
	{
		tree[u][0]=min(tree[2*u][0],tree[2*u+1][0]);
	}
	
	void c(int u,int l,int r,int L,int R,int v)
	{
		if(L>R||L>r||l>R)return ;
		if(L<=l&&R>=r)
		{
			ad(u,v);
			return ;
		}
		pd(u);
		int mid=(l+r)>>1;
		c(2*u,l,mid,L,R,v);
		c(2*u+1,mid+1,r,L,R,v);
		pu(u); 
	}
	
	int qr(int u,int l,int r)
	{
		if(tree[u][0])return l-1;
		if(l==r)return l;
		pd(u);
		int mid=(l+r)>>1;
		if(tree[2*u][0])return qr(2*u+1,mid+1,r);
		return qr(2*u,l,mid);
	}
	
	void cp(int x)
	{
		rk[x][0]=pos[x][0];
		rk[x][1]=pos[x][1];
		rk[x][2]=pos[x][2];
		sort(rk[x],rk[x]+3); 
	}
	
	void upd(int p,int x,int y)
	{
		c(1,1,n,rk[x][0],n,-1);
		c(1,1,n,rk[x][2],n,1);
		c(1,1,n,rk[y][0],n,-1);
		c(1,1,n,rk[y][2],n,1);
		swap(pos[x][p],pos[y][p]);
		cp(x),cp(y);
		c(1,1,n,rk[x][0],n,1);
		c(1,1,n,rk[x][2],n,-1);
		c(1,1,n,rk[y][0],n,1);
		c(1,1,n,rk[y][2],n,-1);
	}
	
	int main()
	{
		n=read(),q=read();
		for(int o=0;o<3;o++)
		{
			for(int i=1;i<=n;i++)
			{
				int a=read();
				pos[a][o]=i;
			}
		}
		for(int i=1;i<=n;i++)
		{
			cp(i);
			c(1,1,n,rk[i][0],n,1);
			c(1,1,n,rk[i][2],n,-1);
		}
		int w=qr(1,1,n);
		while(q--)
		{
			int op=read();
			if(op==1)
			{
				int x=read();
				if(rk[x][0]<=w)cout<<"DA\n";
				else cout<<"NE\n";
			}
			else
			{
				int p=read()-1,x=read(),y=read();
				upd(p,x,y);
				w=qr(1,1,n);
			}
		}
		return 0;
	}
}

int main()
{
//	freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
	kanade::main();
	return 0;
}
/*

*/
``
