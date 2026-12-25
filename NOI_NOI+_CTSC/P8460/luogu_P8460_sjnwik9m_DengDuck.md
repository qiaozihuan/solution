线段树分治的板子题，把每个行每个列看作是一个点，每个表格点相当于行向列连边，多边形就是一个环。

所以我们就求出所有的边，然后存在线段树上，遍历过程中维护并查集即可。

注意并查集不要路径压缩，要写按秩合并。

然后你会发现喜提 $80$ 分。

我找到了之前也拿过 $80$ 的 $\color{red}{\text{z}}\color{black}{\text{ltqwq}}$ 问了一下。

然后两个人都口吐芬芳了。

![](https://cdn.luogu.com.cn/upload/image_hosting/odcj3y4q.png)

判掉就行了。

时间复杂度为 $\mathcal O(n\log n)$，因为调试 $80$ 分所以代码有一些艺术成分很高的调试代码。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define fir first
#define sec second
#define pb push_back
using namespace std;
LL Ecnt=0,dkcnt;
const LL N=3e5+5;
LL n,m,q,fa[N],sz[N];
struct node
{
	LL l,r;
	vector<LL>v;
}t[N*8];
struct edge
{
	LL u,v,l,r;
}E[N*3];
map<pLL,LL>Ma;
LL find(LL x)
{
	if(fa[x]==x)return x;
	return find(fa[x]);
}
void build(LL rt,LL l,LL r)
{
	t[rt].l=l,t[rt].r=r;
	if(l==r)return;
	LL mid=l+r>>1;
	build(rt*2,l,mid),build(rt*2+1,mid+1,r);
	
}
void ins(LL rt,LL x)
{
	if(t[rt].r<E[x].l||E[x].r<t[rt].l)return;
	if(E[x].l<=t[rt].l&&t[rt].r<=E[x].r)
	{
		t[rt].v.pb(x);
		//cout<<t[rt].l<<' '<<t[rt].r<<' '<<x<<endl;
		return;
	}
	ins(rt*2,x),ins(rt*2+1,x);
}
void work(LL rt,LL flg)
{
//	if(rt<=3)
//	{
//		cout<<rt<<endl;
//		for(int i=1;i<=n;i++)	//	for(int i=1;i<=5;i++)
//		{
//			cout<<find(i)<<' ';
//		}
//		cout<<endl;
//		for(int i=n+1;i<=2*n;i++)
//		{
//			cout<<find(i)<<' ';
//		}
//		cout<<endl<<endl;		
//	}

	vector<LL>v;
	for(LL i:t[rt].v)
	{
		LL fx=find(E[i].u),fy=find(E[i].v);
		if(fx==fy||flg)
		{
			flg=1;
			break;
		}
		if(sz[fx]>sz[fy])swap(fx,fy);
		fa[fx]=fy,sz[fy]+=sz[fx];
		v.pb(fx);
	}
	if(t[rt].l==t[rt].r)
	{
		if(t[rt].l)
		{
			dkcnt++;
			if(!flg)puts("No");
			else puts("Yes");
		}
	}
	else work(rt*2,flg),work(rt*2+1,flg);
	reverse(v.begin(),v.end());
	for(LL i:v)
	{
		sz[fa[i]]-=sz[i];
	//	assert(sz[fa[i]]>=sz[i]);
		fa[i]=i;
	
	}	
//	if(rt==1)	cout<<rt<<' '<<t[rt].v<<endl;
}
int main()
{
//	freopen("point8.in","r",stdin);
//	freopen("point8.ans2","w",stdout);
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++)
	{
		LL x,y;
		scanf("%lld%lld",&x,&y);
		y+=n;
		if(Ma.count({x,y}))continue;
		E[++Ecnt]={x,y,0,-1};
		Ma[{x,y}]=Ecnt;
	}
	scanf("%lld",&q);
	for(int i=1;i<=q;i++)
	{
		LL x,y;
		scanf("%lld%lld",&x,&y);
		y+=n;
		if(Ma.count({x,y}))E[Ma[{x,y}]].r=i-1,Ma.erase({x,y});
		else
		{
			E[++Ecnt]={x,y,i,-1};
			Ma[{x,y}]=Ecnt;	
		}
	}
	build(1,0,q);
	for(int i=1;i<=2*n;i++)fa[i]=i;
	for(int i=1;i<=Ecnt;i++)
	{
		if(E[i].r==-1)E[i].r=q;
	//	cout<<E[i].l<<' '<<E[i].r<<endl;
		assert(E[i].l<=E[i].r);
		ins(1,i);
	}
	work(1,0);
//	assert(dkcnt==q);
}
```
