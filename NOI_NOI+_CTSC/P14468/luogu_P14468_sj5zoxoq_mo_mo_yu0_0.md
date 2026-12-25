模板题。

先考虑暴力，我们显然是 $dp_{-2\sim 2}$ 记录当前红色减去蓝色的差来转移。路径上做 dp，动态 dp 即可。

我们用线段树维护的话，$k=5$，时间复杂度 $\mathcal O(N\log^2 Nk^3)$，实现不好会坠机。

一个优化是循环展开实测直接写就过了。

实际上，我们有更好的方式，因为是静态的，我们可以倍增或者猫树做到单 $\log$。

这里给出双 $\log$ 循环展开的代码实现。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace Firefly{

	int n,q;
	const int N=1e5+10;
	int a[N],b[N],aa[N],bb[N];
	vector<int>g[N];
	
	struct Matrix{
		int x[5][5];
		Matrix operator *(const Matrix B){
			Matrix c;memset(c.x,-0x3f3f3f3f,sizeof c);
			c.x[0][0]=max(c.x[0][0],x[0][0]+B.x[0][0]);
			c.x[0][0]=max(c.x[0][0],x[0][1]+B.x[1][0]);
			c.x[0][0]=max(c.x[0][0],x[0][2]+B.x[2][0]);
			c.x[0][0]=max(c.x[0][0],x[0][3]+B.x[3][0]);
			c.x[0][0]=max(c.x[0][0],x[0][4]+B.x[4][0]);
			c.x[0][1]=max(c.x[0][1],x[0][0]+B.x[0][1]);
			c.x[0][1]=max(c.x[0][1],x[0][1]+B.x[1][1]);
			c.x[0][1]=max(c.x[0][1],x[0][2]+B.x[2][1]);
			c.x[0][1]=max(c.x[0][1],x[0][3]+B.x[3][1]);
			c.x[0][1]=max(c.x[0][1],x[0][4]+B.x[4][1]);
			c.x[0][2]=max(c.x[0][2],x[0][0]+B.x[0][2]);
			c.x[0][2]=max(c.x[0][2],x[0][1]+B.x[1][2]);
			c.x[0][2]=max(c.x[0][2],x[0][2]+B.x[2][2]);
			c.x[0][2]=max(c.x[0][2],x[0][3]+B.x[3][2]);
			c.x[0][2]=max(c.x[0][2],x[0][4]+B.x[4][2]);
			c.x[0][3]=max(c.x[0][3],x[0][0]+B.x[0][3]);
			c.x[0][3]=max(c.x[0][3],x[0][1]+B.x[1][3]);
			c.x[0][3]=max(c.x[0][3],x[0][2]+B.x[2][3]);
			c.x[0][3]=max(c.x[0][3],x[0][3]+B.x[3][3]);
			c.x[0][3]=max(c.x[0][3],x[0][4]+B.x[4][3]);
			c.x[0][4]=max(c.x[0][4],x[0][0]+B.x[0][4]);
			c.x[0][4]=max(c.x[0][4],x[0][1]+B.x[1][4]);
			c.x[0][4]=max(c.x[0][4],x[0][2]+B.x[2][4]);
			c.x[0][4]=max(c.x[0][4],x[0][3]+B.x[3][4]);
			c.x[0][4]=max(c.x[0][4],x[0][4]+B.x[4][4]);
			c.x[1][0]=max(c.x[1][0],x[1][0]+B.x[0][0]);
			c.x[1][0]=max(c.x[1][0],x[1][1]+B.x[1][0]);
			c.x[1][0]=max(c.x[1][0],x[1][2]+B.x[2][0]);
			c.x[1][0]=max(c.x[1][0],x[1][3]+B.x[3][0]);
			c.x[1][0]=max(c.x[1][0],x[1][4]+B.x[4][0]);
			c.x[1][1]=max(c.x[1][1],x[1][0]+B.x[0][1]);
			c.x[1][1]=max(c.x[1][1],x[1][1]+B.x[1][1]);
			c.x[1][1]=max(c.x[1][1],x[1][2]+B.x[2][1]);
			c.x[1][1]=max(c.x[1][1],x[1][3]+B.x[3][1]);
			c.x[1][1]=max(c.x[1][1],x[1][4]+B.x[4][1]);
			c.x[1][2]=max(c.x[1][2],x[1][0]+B.x[0][2]);
			c.x[1][2]=max(c.x[1][2],x[1][1]+B.x[1][2]);
			c.x[1][2]=max(c.x[1][2],x[1][2]+B.x[2][2]);
			c.x[1][2]=max(c.x[1][2],x[1][3]+B.x[3][2]);
			c.x[1][2]=max(c.x[1][2],x[1][4]+B.x[4][2]);
			c.x[1][3]=max(c.x[1][3],x[1][0]+B.x[0][3]);
			c.x[1][3]=max(c.x[1][3],x[1][1]+B.x[1][3]);
			c.x[1][3]=max(c.x[1][3],x[1][2]+B.x[2][3]);
			c.x[1][3]=max(c.x[1][3],x[1][3]+B.x[3][3]);
			c.x[1][3]=max(c.x[1][3],x[1][4]+B.x[4][3]);
			c.x[1][4]=max(c.x[1][4],x[1][0]+B.x[0][4]);
			c.x[1][4]=max(c.x[1][4],x[1][1]+B.x[1][4]);
			c.x[1][4]=max(c.x[1][4],x[1][2]+B.x[2][4]);
			c.x[1][4]=max(c.x[1][4],x[1][3]+B.x[3][4]);
			c.x[1][4]=max(c.x[1][4],x[1][4]+B.x[4][4]);
			c.x[2][0]=max(c.x[2][0],x[2][0]+B.x[0][0]);
			c.x[2][0]=max(c.x[2][0],x[2][1]+B.x[1][0]);
			c.x[2][0]=max(c.x[2][0],x[2][2]+B.x[2][0]);
			c.x[2][0]=max(c.x[2][0],x[2][3]+B.x[3][0]);
			c.x[2][0]=max(c.x[2][0],x[2][4]+B.x[4][0]);
			c.x[2][1]=max(c.x[2][1],x[2][0]+B.x[0][1]);
			c.x[2][1]=max(c.x[2][1],x[2][1]+B.x[1][1]);
			c.x[2][1]=max(c.x[2][1],x[2][2]+B.x[2][1]);
			c.x[2][1]=max(c.x[2][1],x[2][3]+B.x[3][1]);
			c.x[2][1]=max(c.x[2][1],x[2][4]+B.x[4][1]);
			c.x[2][2]=max(c.x[2][2],x[2][0]+B.x[0][2]);
			c.x[2][2]=max(c.x[2][2],x[2][1]+B.x[1][2]);
			c.x[2][2]=max(c.x[2][2],x[2][2]+B.x[2][2]);
			c.x[2][2]=max(c.x[2][2],x[2][3]+B.x[3][2]);
			c.x[2][2]=max(c.x[2][2],x[2][4]+B.x[4][2]);
			c.x[2][3]=max(c.x[2][3],x[2][0]+B.x[0][3]);
			c.x[2][3]=max(c.x[2][3],x[2][1]+B.x[1][3]);
			c.x[2][3]=max(c.x[2][3],x[2][2]+B.x[2][3]);
			c.x[2][3]=max(c.x[2][3],x[2][3]+B.x[3][3]);
			c.x[2][3]=max(c.x[2][3],x[2][4]+B.x[4][3]);
			c.x[2][4]=max(c.x[2][4],x[2][0]+B.x[0][4]);
			c.x[2][4]=max(c.x[2][4],x[2][1]+B.x[1][4]);
			c.x[2][4]=max(c.x[2][4],x[2][2]+B.x[2][4]);
			c.x[2][4]=max(c.x[2][4],x[2][3]+B.x[3][4]);
			c.x[2][4]=max(c.x[2][4],x[2][4]+B.x[4][4]);
			c.x[3][0]=max(c.x[3][0],x[3][0]+B.x[0][0]);
			c.x[3][0]=max(c.x[3][0],x[3][1]+B.x[1][0]);
			c.x[3][0]=max(c.x[3][0],x[3][2]+B.x[2][0]);
			c.x[3][0]=max(c.x[3][0],x[3][3]+B.x[3][0]);
			c.x[3][0]=max(c.x[3][0],x[3][4]+B.x[4][0]);
			c.x[3][1]=max(c.x[3][1],x[3][0]+B.x[0][1]);
			c.x[3][1]=max(c.x[3][1],x[3][1]+B.x[1][1]);
			c.x[3][1]=max(c.x[3][1],x[3][2]+B.x[2][1]);
			c.x[3][1]=max(c.x[3][1],x[3][3]+B.x[3][1]);
			c.x[3][1]=max(c.x[3][1],x[3][4]+B.x[4][1]);
			c.x[3][2]=max(c.x[3][2],x[3][0]+B.x[0][2]);
			c.x[3][2]=max(c.x[3][2],x[3][1]+B.x[1][2]);
			c.x[3][2]=max(c.x[3][2],x[3][2]+B.x[2][2]);
			c.x[3][2]=max(c.x[3][2],x[3][3]+B.x[3][2]);
			c.x[3][2]=max(c.x[3][2],x[3][4]+B.x[4][2]);
			c.x[3][3]=max(c.x[3][3],x[3][0]+B.x[0][3]);
			c.x[3][3]=max(c.x[3][3],x[3][1]+B.x[1][3]);
			c.x[3][3]=max(c.x[3][3],x[3][2]+B.x[2][3]);
			c.x[3][3]=max(c.x[3][3],x[3][3]+B.x[3][3]);
			c.x[3][3]=max(c.x[3][3],x[3][4]+B.x[4][3]);
			c.x[3][4]=max(c.x[3][4],x[3][0]+B.x[0][4]);
			c.x[3][4]=max(c.x[3][4],x[3][1]+B.x[1][4]);
			c.x[3][4]=max(c.x[3][4],x[3][2]+B.x[2][4]);
			c.x[3][4]=max(c.x[3][4],x[3][3]+B.x[3][4]);
			c.x[3][4]=max(c.x[3][4],x[3][4]+B.x[4][4]);
			c.x[4][0]=max(c.x[4][0],x[4][0]+B.x[0][0]);
			c.x[4][0]=max(c.x[4][0],x[4][1]+B.x[1][0]);
			c.x[4][0]=max(c.x[4][0],x[4][2]+B.x[2][0]);
			c.x[4][0]=max(c.x[4][0],x[4][3]+B.x[3][0]);
			c.x[4][0]=max(c.x[4][0],x[4][4]+B.x[4][0]);
			c.x[4][1]=max(c.x[4][1],x[4][0]+B.x[0][1]);
			c.x[4][1]=max(c.x[4][1],x[4][1]+B.x[1][1]);
			c.x[4][1]=max(c.x[4][1],x[4][2]+B.x[2][1]);
			c.x[4][1]=max(c.x[4][1],x[4][3]+B.x[3][1]);
			c.x[4][1]=max(c.x[4][1],x[4][4]+B.x[4][1]);
			c.x[4][2]=max(c.x[4][2],x[4][0]+B.x[0][2]);
			c.x[4][2]=max(c.x[4][2],x[4][1]+B.x[1][2]);
			c.x[4][2]=max(c.x[4][2],x[4][2]+B.x[2][2]);
			c.x[4][2]=max(c.x[4][2],x[4][3]+B.x[3][2]);
			c.x[4][2]=max(c.x[4][2],x[4][4]+B.x[4][2]);
			c.x[4][3]=max(c.x[4][3],x[4][0]+B.x[0][3]);
			c.x[4][3]=max(c.x[4][3],x[4][1]+B.x[1][3]);
			c.x[4][3]=max(c.x[4][3],x[4][2]+B.x[2][3]);
			c.x[4][3]=max(c.x[4][3],x[4][3]+B.x[3][3]);
			c.x[4][3]=max(c.x[4][3],x[4][4]+B.x[4][3]);
			c.x[4][4]=max(c.x[4][4],x[4][0]+B.x[0][4]);
			c.x[4][4]=max(c.x[4][4],x[4][1]+B.x[1][4]);
			c.x[4][4]=max(c.x[4][4],x[4][2]+B.x[2][4]);
			c.x[4][4]=max(c.x[4][4],x[4][3]+B.x[3][4]);
			c.x[4][4]=max(c.x[4][4],x[4][4]+B.x[4][4]);
			return c;
		}
		void print(){
			for(int i=0;i<5;i++)
			{
				for(int j=0;j<5;j++)cout<<(x[i][j]==-4485090715960753727?-100:x[i][j])<<' ';
				cout<<'\n';
			}
		} 
	}one;
	
	int son[N],top[N],siz[N],fa[N],dep[N],dfn[N],dfc;
	
	void dfs(int u,int from){
		dep[u]=dep[from]+1;
		fa[u]=from;
		siz[u]=1;
		for(int v:g[u]){
			if(v==from)continue;
			dfs(v,u);
			siz[u]+=siz[v];
			if(siz[v]>=siz[son[u]])son[u]=v;
		}				
	}
	void dfs2(int u,int tp){
		dfn[u]=++dfc;
		top[u]=tp;
		if(son[u]==0)return;
		dfs2(son[u],tp);
		for(int v:g[u])if(v!=son[u]&&v!=fa[u])dfs2(v,v);
	}
	
	namespace Segment{
		#define ls (k<<1)
		#define rs (k<<1|1)
		#define mid ((l+r)>>1)
		Matrix seg[N<<2],seg2[N<<2];
		void pushup(int k){
			seg[k]=seg[ls]*seg[rs];
			seg2[k]=seg2[rs]*seg2[ls];
		}
		void build(int k,int l,int r){
			if(l==r){
				memset(seg[k].x,-0x3f3f3f3f,sizeof seg[k].x);
				seg[k].x[0][1]=a[l];
				seg[k].x[1][2]=a[l];
				seg[k].x[2][3]=a[l];
				seg[k].x[3][4]=a[l];
				seg[k].x[1][0]=b[l];
				seg[k].x[2][1]=b[l];
				seg[k].x[3][2]=b[l];
				seg[k].x[4][3]=b[l];
				memset(seg2[k].x,-0x3f3f3f3f,sizeof seg2[k].x);
				seg2[k].x[0][1]=a[l];
				seg2[k].x[1][2]=a[l];
				seg2[k].x[2][3]=a[l];
				seg2[k].x[3][4]=a[l];
				seg2[k].x[1][0]=b[l];
				seg2[k].x[2][1]=b[l];
				seg2[k].x[3][2]=b[l];
				seg2[k].x[4][3]=b[l];
//				cout<<"print point "<<l<<'\n';
//				seg[k].print();
//				seg2[k].print();
				return; 
			}
			build(ls,l,mid);
			build(rs,mid+1,r);
			pushup(k);
		}
		Matrix query(int k,int l,int r,int x,int y){
			if(l>y||r<x)return one;
			if(l>=x&&r<=y)return seg[k];
			return query(ls,l,mid,x,y)*query(rs,mid+1,r,x,y);
		}
		Matrix query2(int k,int l,int r,int x,int y){
			if(l>y||r<x)return one;
			if(l>=x&&r<=y)return seg2[k];
			return query2(rs,mid+1,r,x,y)*query2(ls,l,mid,x,y);
		}
	}using namespace Segment;
	
	void main(){
		memset(one.x,-0x3f3f3f3f,sizeof one.x);
		for(int i=0;i<5;i++)one.x[i][i]=0;
		cin>>n>>q;
		for(int i=1;i<=n;i++)cin>>aa[i];
		for(int i=1;i<=n;i++)cin>>bb[i];
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		
		dfs(1,0);
		dfs2(1,1);
		for(int i=1;i<=n;i++)a[dfn[i]]=aa[i],b[dfn[i]]=bb[i];
		build(1,1,n);
		while(q--){
			int u,v;
			cin>>u>>v;
			bool rev=0;
			vector<Matrix>vec,vecc;
			int tmp=0;
			while(top[u]!=top[v]){
				++tmp;
				if(dep[top[u]]<dep[top[v]])swap(u,v),rev^=1;
				if(rev)vecc.push_back(query(1,1,n,dfn[top[u]],dfn[u]));
				else vec.push_back(query2(1,1,n,dfn[top[u]],dfn[u]));
				u=fa[top[u]];
			}
			if(dep[u]>dep[v])swap(u,v),rev^=1;
			if(rev)vec.push_back(query2(1,1,n,dfn[u],dfn[v]));
			else vecc.push_back(query(1,1,n,dfn[u],dfn[v]));
			reverse(vecc.begin(),vecc.end()); 
			Matrix mt;
			memset(mt.x,-0x3f3f3f3f,sizeof mt.x);
			mt.x[0][2]=0;
			for(auto i:vec)mt=mt*i;
			for(auto i:vecc)mt=mt*i;
			cout<<max({mt.x[0][0],mt.x[0][1],mt.x[0][2],mt.x[0][3],mt.x[0][4]})<<'\n';
		}
	}
}

/*
harmonija <large.01.in> harmonija.out
fc harmonija.out large.01.ans
harmonija <large.02.in> harmonija.out
fc harmonija.out large.02.ans
harmonija <large.03.in> harmonija.out
fc harmonija.out large.03.ans
harmonija <large.04.in> harmonija.out
fc harmonija.out large.04.ans
harmonija <large.05.in> harmonija.out
fc harmonija.out large.05.ans
*/

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
