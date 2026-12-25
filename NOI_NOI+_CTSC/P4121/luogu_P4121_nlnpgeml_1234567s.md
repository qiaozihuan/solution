求动态连通块个数。  
无法直接做，考虑使用时间分治使影响个数可控。  
具体地，对时间开线段树，将每种连边影响的时间范围用永久化标记的形式挂到树上，用回滚的方式加入所有影响。    
内部判断连通性，使用回滚并查集或动态树维护。  
```cpp
//依旧是时间分治
//找出会和周围点连边的范围,进行修改 
//两个并查集分别维护不同颜色的连通块数量 
#include<bits/stdc++.h>
using namespace std;
#define N 205
#define M 10005
namespace lzz
{
	int n,m,q;
	struct kkk
	{
		int u,v,l,r,c;//加一维颜色 
	}t[M<<4];//边 
	struct node
	{
		vector<kkk>mq;//存储所有修改询问 
	}tree[M<<2];
	int col[N][N];
	void modify(int p,int l,int r,kkk val)
	{
		if(l>val.r||r<val.l)return ;
		if(val.l<=l&&r<=val.r)//这里注意,时间被修改完全覆盖再加入 
		{
			tree[p].mq.push_back(val);
			return ;
		}
		int mid=(l+r)>>1;
		modify(p<<1,l,mid,val),modify(p<<1|1,mid+1,r,val);
	}
	map<pair<int,int> ,int>bj;
	int init(int u,int v)
	{
		if(bj[{u,v}])return bj[{u,v}];
		bj[{u,v}]=++m;
		t[m].u=u,t[m].v=v;
		return m;
	}
	int dx[5]={0,0,1,-1},dy[5]={1,-1,0,0};
	int get(int x,int y){return (x-1)*n+y;}
	void change(int x,int y,int tm)//改单点 
	{
		if(tm!=0)col[x][y]^=1;
		for(int i=0;i<4;i++)
		{
			int ex=x+dx[i],ey=y+dy[i];
			if(ex>n||ey>n||ex<1||ey<1)continue;
			int u=get(x,y),v=get(ex,ey);
			if(u>v)swap(u,v);
			if(col[x][y]==col[ex][ey])
			{
				int now=init(u,v);
				t[now].l=tm,t[now].c=col[x][y];//从此刻开始连接
			}
			else //之前一定是连过的 
			{
				if(tm==0)continue;
				t[bj[{u,v}]].r=tm;//生效区间趋势
				bj[{u,v}]=0;
			} 
		}
	}
	//记录每条边存在的时间 
	struct huisu
	{
		int x,fa_x,size_x;
		int y,fa_y,size_y;
	};
	struct DSU
	{
		int ans;
		int fa[N*N],size[N*N];
		huisu stk[M<<2]; int top;
		int find(int x){return x==fa[x]?x:find(fa[x]);}
		void init(){for(int i=1;i<=n*n;i++)fa[i]=i,size[i]=1;}
		void merge(int u,int v)//每次栈中都会使其少一个连通块 
		{
			u=find(u),v=find(v);
			if(u==v)return ; ans++;
			if(size[u]<size[v])swap(u,v);
			stk[++top]={u,fa[u],size[u],v,fa[v],size[v]};
			size[u]+=size[v],fa[v]=u;//合并 
		}
		void del(int now)
		{
			while(top>now)//改掉 
			{
				ans--;
				int x=stk[top].x,fax=stk[top].fa_x,sizex=stk[top].size_x;
				int y=stk[top].y,fay=stk[top].fa_y,sizey=stk[top].size_y;
				fa[x]=fax,size[x]=sizex;
				fa[y]=fay,size[y]=sizey;
				top--;
			}
		}
	}T[2]; 
	int ans1[M],ans2[M];
	void query(int p,int l,int r)
	{
		int mid=(l+r)>>1;
		int now1=T[0].top,now2=T[1].top;//滚回还没有执行这些操作的时候 
		for(int i=0;i<tree[p].mq.size();i++)
		{
			int u=tree[p].mq[i].u,v=tree[p].mq[i].v,c=tree[p].mq[i].c;
			T[c].merge(u,v);
		}
		if(l==r)ans1[l]=T[0].ans,ans2[l]=T[1].ans;
		else query(p<<1,l,mid),query(p<<1|1,mid+1,r);
		T[0].del(now1),T[1].del(now2);
	}
	int blk[M];
	int main()
	{
		cin>>n;
		for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)cin>>col[i][j],blk[0]+=col[i][j];
		for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)change(i,j,0);//时间
		cin>>q;
		for(int i=1;i<=q;i++)
		{
			int x,y;
			cin>>x>>y,blk[i]-=col[x][y],change(x,y,i);
			blk[i]+=blk[i-1]+col[x][y];
		} 
		for(int i=1;i<=m;i++)
		{
			if(t[i].r==0)t[i].r=q+1; t[i].r--;
			modify(1,1,q,t[i]);
		}
		T[0].init(),T[1].init(),query(1,1,q);
		for(int i=1;i<=q;i++)cout<<blk[i]-ans2[i]<<' '<<(n*n-blk[i])-ans1[i]<<'\n';
		return 0;
	}
}
int main()
{
	return lzz::main();
}
```
