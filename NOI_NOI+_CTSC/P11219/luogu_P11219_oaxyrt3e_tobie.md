直接考虑操作策略似乎有点困难，考虑这么一个弱化：假设当前操作序列长度为 $n$，小 X 可以一次染一个长度为 $n-1$ 的连续段，小 Y 每次只能染一个长度为 $1$ 的单点，在这种情况下小 X 能否完成目标？

很遗憾，即使小 X 在如此巨大的优势下仍然无法获胜。究其原因，小 Y 只需要防守好编号为 $1$ 和 $n$ 的点，则这两个点在任何时刻都不能同时变成红色，就可以打乱小 X 的操作。

所以，我们考虑从 "小 X 在什么情况下无法达到目标" 出发进行考虑。从上面的例子可以观察到，只要小 Y 能够控制两个点 $a,b$，并且小 X 无法同时对 $a,b$ 位置染色，那小 X 就寄了。

显然我们让小 Y 防守好他能控制到的最左和最右的点一定不劣。

那我们接下来从反面考虑：如果小 X 能够一步之内对这染色两个点，能不能达到目标？

其实是可以的。假设小 Y 能防守 $L,R$ 两个位置，则小 X 可以进行单点修改 $[1,L)$ 和 $(R,n]$ 中的点，把它们蚕食干净后，一步端掉 $[L,R]$ 即可。

所以我们把这题转换成两个部分：

- 找到小 Y 能够防守到的最靠边的点 $L,R$
- 查询小 X 能否在一步内覆盖 $[L,R]$

第二部分我们只要求出 $[L,R]$ 内所有数的和即可，可以用树状数组维护。

对于第一部分，我们发现，小 Y 在把 $c_2$ 的长度全部用上一定不劣，所以考虑维护 $b_i\leftarrow \sum_{j\in[i,i+c_2)} a_j$ 之后线段树二分即可。

```cpp
#include<iostream>
#include<cstdio>
using namespace std;
typedef long long ll;
const int N=6e5+9;
int n,Q,c1,c2,w1,w2;
ll a[N];
ll sL[N],sR[N];

ll BIT[N];
void Add(int i,int x){for(;i<=n;i+=(i&(-i))) BIT[i]+=x;}
ll Ask(int i){ll x=0;for(;i;i-=(i&(-i))) x+=BIT[i];return x;}
ll Ask(int l,int r){return Ask(r)-Ask(l-1);}

class SegTree{
private:
#define lson (u<<1)
#define rson ((u<<1)|1)
#define mid ((l+r)/2)
	ll mx[N<<2],tag[N<<2];
	void pushup(int u){mx[u]=max(mx[lson],mx[rson]);}
	void Add(int u,int x){mx[u]+=x,tag[u]+=x;}
	void pushdown(int u)
	{
		if(tag[u]==0) return;
		Add(lson,tag[u]);Add(rson,tag[u]);
		tag[u]=0;
	}
	void Build(int u,int l,int r,ll *num)
	{
		tag[u]=0;
		if(l==r) return mx[u]=num[l],void();
		Build(lson,l,mid,num);Build(rson,mid+1,r,num);
		pushup(u);
	}
	void Modify(int u,int l,int r,int L,int R,int x)
	{
		if(L<=l&&r<=R) return Add(u,x);
		pushdown(u);
		if(L<=mid) Modify(lson,l,mid,L,R,x);
		if(mid<R) Modify(rson,mid+1,r,L,R,x);
		pushup(u);
	}
	ll Query(int u,int l,int r,int L,int R)
	{
		if(L<=l&&r<=R) return mx[u];
		pushdown(u);
		if(L<=mid&&mid<R) return max(Query(lson,l,mid,L,R),Query(rson,mid+1,r,L,R));
		return L<=mid?Query(lson,l,mid,L,R):Query(rson,mid+1,r,L,R);
	}
	int getpos1(int u,int l,int r,int x,int d)
	{
		if(l>=x&&mx[u]<=d) return r+1;
		if(l==r) return l;
		pushdown(u);
		if(x<=mid)
		{
			int res=getpos1(lson,l,mid,x,d);
			if(res<=mid) return res;
		}
		return getpos1(rson,mid+1,r,x,d);
	}
	int getpos2(int u,int l,int r,int x,int d)
	{
		if(r<=x&&mx[u]<=d) return l-1;
		if(l==r) return l;
		pushdown(u);
		if(x>mid)
		{
			int res=getpos2(rson,mid+1,r,x,d);
			if(res>mid) return res;
		}
		return getpos2(lson,l,mid,x,d);
	}
#undef lson
#undef rson
#undef mid
public:
	void Modify(int l,int r,int x){Modify(1,1,n,l,r,x);}
	ll Query(int l,int r){return Query(1,1,n,l,r);}
	void Build(ll *num){Build(1,1,n,num);}
	int getpos1(int x,int d){return getpos1(1,1,n,x,d);}
	int getpos2(int x,int d){return getpos2(1,1,n,x,d);}
};
SegTree xds_a,xds_sL,xds_sR;


ll Read()
{
	ll x=0;
	char ch=getchar();
	while(ch<'0'||'9'<ch) ch=getchar();
	while('0'<=ch&&ch<='9') x=x*10+ch-'0',ch=getchar();
	return x;
}

signed main()
{
//	freopen("seq.in","r",stdin);
//	freopen("seq.out","w",stdout);
	n=Read(),Q=Read(),c1=Read(),c2=Read(),w1=Read(),w2=Read();
	for(int i=1;i<=n;i++) a[i]=Read();
	
	for(int i=1;i<=n;i++) Add(i,a[i]);
	for(int i=1;i+c2-1<=n;i++) sL[i]=Ask(i,i+c2-1);
	for(int i=n;i>=c2;i--) sR[i]=Ask(i-c2+1,i);
	xds_a.Build(a);
	xds_sL.Build(sL);
	xds_sR.Build(sR);
	
	while(Q--)
	{
		int op,x,y;
		op=Read(),x=Read(),y=Read();
		if(op==1)
		{
			a[x]+=y;
			Add(x,y);
			xds_a.Modify(x,x,y);
			xds_sL.Modify(max(x-c2+1,1),x,y);
			xds_sR.Modify(x,min(x+c2-1,n),y);
		}
		else
		{
			if(xds_a.Query(x,y)>w1){puts("tetris");continue;}
			int L0=-1,R0=-1;
			if(y-x+1<=c2)
			{
				if(Ask(x,y)>w2) L0=x,R0=y;
			}
			else
			{
				L0=xds_sL.getpos1(x,w2),R0=xds_sR.getpos2(y,w2);
				if(L0>y-c2+1) L0=R0=-1;
			}
			if(L0==-1) puts("cont");
			else
			{
				if(R0-L0+1>c1) puts("tetris");
				else if(Ask(L0,R0)>w1) puts("tetris");
				else puts("cont");
			}
		}
	}
}
```
