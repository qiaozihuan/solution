记录一下这种套路：回滚。

答案实际上是每个点到根的链并在一起，最后抠掉所有点的 LCA 到根的链。后者是可以用两个 ST 做到 $O(1)$ 的，不再赘述，重点看前者。

类似 HH 的项链，固定右端点，考虑这个前缀的所有链，称经过这个点的最后一个链的不是根的端点的编号为最后时间，这样就可以把所有最后时间在区间中的相加得到答案。

现在的问题是假如加入一个新的链该怎么办。显然只需要把链上所有点的最后时间都赋为新链的编号即可。这个拉到根的操作特别像 LCT 的 access，所以直接维护每种最后时间的个数，然后 access 中进行单点修改，最后查答案用区间查询，树状数组就行。

来观察一下这个和 HH 的项链的联系：固定右端点，算出每一次把左端点向左拉产生的贡献。这种题都可以看作“回滚”套路题，其特点就是右端点向右移动时修改的时间复杂度很低。

时间复杂度 $O((n+q)\log n+m(\log^2n+\log m))$。
```cpp
#include<algorithm>
#include<iostream>
#include<vector>
const int N=100001;
struct Fenwick
{
	int c[N];
	void add(int x,int d)
	{
		for(x++;x<N;x+=x&-x)
			c[x]+=d;
		return;
	}
	int pre(int x)
	{
		int r=0;
		for(;x;x^=x&-x)
			r+=c[x];
		return r;
	}
	int sum(int x,int y){return pre(y)-pre(x);}
}f;
struct LCT
{
	struct node
	{
		int col,siz;
		node*fa,*son[2];
	}e[N];
	LCT(){for(int i=0;i<N;i++)e[i].fa=e[i].son[0]=e[i].son[1]=nullptr;}
	node*get(int x){return &e[x];}
	void rotate(node*p)
	{
		if(p==nullptr||p->fa==nullptr||p->fa->son[0]!=p&&p->fa->son[1]!=p)
			return;
		node*q=p->fa;
		q->siz-=p->siz,p->siz+=q->siz,p->col=q->col;
		if(q->son[0]==p)
			q->son[0]=p->son[1],q->son[0]!=nullptr?q->son[0]->fa=q,q->siz+=q->son[0]->siz:0,p->son[1]=q;
		else
			q->son[1]=p->son[0],q->son[1]!=nullptr?q->son[1]->fa=q,q->siz+=q->son[1]->siz:0,p->son[0]=q;
		if(q->fa!=nullptr&&(q->fa->son[0]==q||q->fa->son[1]==q))
			q->fa->son[q->fa->son[0]!=q]=p;
		p->fa=q->fa,q->fa=p;
		return;
	}
	void splay(node*x)
	{
		if(x==nullptr)
			return;
		for(node*f;f=x->fa,f!=nullptr&&(f->son[0]==x||f->son[1]==x);rotate(x))
			if(f->fa!=nullptr&&(f->fa->son[0]==f||f->fa->son[1]==f))
				rotate((f->fa->son[0]!=f)==(x->fa->son[0]!=x)?f:x);
		return;
	}
	node*access(node*x,int col)
	{
		if(x==nullptr)
			return nullptr;
		splay(x);
		int s=0,y=(x->son[0]!=nullptr?x->son[0]->siz:0)+1;
		if(~x->col)
			f.add(x->col,-y);
		s+=y,x->son[1]=nullptr,x->siz=y,x->col=col;
		node*p=x;
		for(x=x->fa;x!=nullptr;p=x,x=x->fa)
		{
			splay(x),s+=y=(x->son[0]!=nullptr?x->son[0]->siz:0)+1;
			if(~x->col)
				f.add(x->col,-y);
			x->son[1]=p,x->siz=y+p->siz,x->col=col;
		}
		f.add(col,s);
		return p;
	}
}lct;
std::vector<int>G[N];
int fa[N],ti,dfn[N],eu[21][N<<2|1],c[N],mac[21][N],mic[21][N],ans[N];
std::vector<std::pair<int,int>>qu[N];
void dfs(int x,int d=0)
{
	dfn[x]=ti,eu[0][ti++]=d,lct.get(x)->col=-1,lct.get(x)->siz=1;
	for(int y:G[x])
		if(fa[x]!=y)
			fa[y]=x,lct.get(y)->fa=lct.get(x),dfs(y,d+1),eu[0][ti++]=d;
	return;
}
int main()
{
	std::ios::sync_with_stdio(0),std::cin.tie(nullptr);
	int n,m,q;
	std::cin>>n>>m>>q;
	for(int i=1;i<n;i++)
	{
		int a,b;
		std::cin>>a>>b,G[a].emplace_back(b),G[b].emplace_back(a);
	}
	dfs(1);
	for(int i=0;i<20;i++)
		for(int j=0;j<=ti-(1<<i+1);j++)
			eu[i+1][j]=std::min(eu[i][j],eu[i][j+(1<<i)]);
	for(int i=0;i<m;i++)
		std::cin>>c[i],mic[0][i]=mac[0][i]=dfn[c[i]];
	for(int i=0;i<20;i++)
		for(int j=0;j<=m-(1<<i+1);j++)
			mic[i+1][j]=std::min(mic[i][j],mic[i][j+(1<<i)]),mac[i+1][j]=std::max(mac[i][j],mac[i][j+(1<<i)]);
	for(int i=0;i<q;i++)
	{
		int l,r;
		std::cin>>l>>r,qu[r].emplace_back(--l,i);
		int t=__builtin_log2(r-l),x=std::min(mic[t][l],mic[t][r-(1<<t)]),y=std::max(mac[t][l],mac[t][r-(1<<t)])+1;
		t=__builtin_log2(y-x),ans[i]-=std::min(eu[t][x],eu[t][y-(1<<t)]);
	}
	for(int i=0;i<=m;i++)
	{
		for(std::pair<int,int>j:qu[i])
			ans[j.second]+=f.sum(j.first,i);
		lct.access(lct.get(c[i]),i);
	}
	for(int i=0;i<q;i++)
		std::cout<<ans[i]<<'\n';
	return 0;
}
```
