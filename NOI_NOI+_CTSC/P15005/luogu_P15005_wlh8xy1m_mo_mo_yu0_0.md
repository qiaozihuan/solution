写的第一道整体二分，考场考了个板子。

删边连通块信息，考虑时光倒流加并查集。暴力就是一次次操作的做，然后查询即可。

$q$ 个询问具有单调性，最近时间问题，整体二分就做完了。

```c++
#include<bits/stdc++.h>
#define int long long
#define pll pair<int,int> 
using namespace std;

namespace Firefly{

	int n,m,t,q;
	const int N=2e5+10;
	int a[N];
	set<pll>st;
	struct opt{
		int op;
		pll ed;
		int x,v;
	}o[N];
	namespace DSU{
		int fa[N],siz[N],sum[N];
		void init(){
			for(int i=1;i<=n;i++)
			fa[i]=i,siz[i]=1,sum[i]=a[i];
		}
		stack<opt>stk;
		int Find(int x){
			return x==fa[x]?x:Find(fa[x]);
		}
		void Union(int x,int y){
			x=Find(x),y=Find(y);
			opt tmp;
			if(x==y){
				tmp.op=0;
				stk.push(tmp);
				return;
			}
			tmp.op=1;
			if(siz[x]<siz[y])swap(x,y); 
			tmp.ed={x,y};
			fa[y]=x;
			sum[x]+=sum[y];
			siz[x]+=siz[y];
			stk.push(tmp);
		}
		void deledge(int x,int y){
			siz[x]-=siz[y],sum[x]-=sum[y];
			fa[y]=y;
		}
		void add(int x,int v){
			x=Find(x);
			sum[x]+=v;
			opt tmp;tmp.op=2;
			tmp.x=x,tmp.v=v;
			stk.push(tmp);
		} 
		void undo(){
			auto tp=stk.top();
			stk.pop();
			if(tp.op==0)return;
			if(tp.op==1)deledge(tp.ed.first,tp.ed.second);
			else sum[Find(tp.x)]-=tp.v;
		}	
	}using namespace DSU;

	struct query{
		int x,y,z;
	}qs[N];
	int ans[N];
	bool check(int i){
		int x=qs[i].x;
		int y=qs[i].y;
		int z=qs[i].z;
		return sum[Find(x)]+sum[Find(y)]>=z;
	} 
	
	void Do(int i){
		if(o[i].op==1)Union(o[i].ed.first,o[i].ed.second);
		else add(o[i].x,o[i].v);
	}
	
	void solve(int L,int R,vector<int>qry){
		if(qry.empty())return;
		if(L==R){
			for(int i:qry)ans[i]=L-1;
			return;
		}
		int mid=(L+R)>>1;
		for(int i=R;i>mid;i--)Do(i);
		vector<int>q1,q2;
		for(int i:qry){
			if(check(i))q2.push_back(i);
			else q1.push_back(i);
		}
		for(int i=R;i>mid;i--)undo();
		solve(mid+1,R,q2);
		for(int i=R;i>mid;i--)Do(i);
		solve(L,mid,q1);
		for(int i=R;i>mid;i--)undo();
	}
	
	void main(){
		cin>>n>>m>>t>>q;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=m;i++){
			int u,v;cin>>u>>v;
			if(u>v)swap(u,v);
			st.insert({u,v}); 
		} 
		for(int i=1;i<=t;i++){
			int op;
			cin>>op;
			o[i].op=op; 
			if(op==1){
				int u,v;
				cin>>u>>v;
				if(u>v)swap(u,v);
				st.erase({u,v});
				o[i].ed={u,v};
			}
			else{
				cin>>o[i].x>>o[i].v;
				a[o[i].x]-=o[i].v;
			}
		}
		init();
		for(auto edge:st){
			int u=edge.first;
			int v=edge.second;
			Union(u,v);
		}
		vector<int>qry;
		memset(ans,-1,sizeof ans);
		for(int i=1;i<=q;i++){
			cin>>qs[i].x>>qs[i].y>>qs[i].z;
			if(check(i))ans[i]=t;
		}
		for(int i=t;i>=1;i--)Do(i);
		for(int i=1;i<=q;i++){
			if(!check(i))ans[i]=-1;
			else if(ans[i]!=t)qry.push_back(i);
		}
		for(int i=t;i>=1;i--)undo();
		solve(1,t,qry);
		for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	}
}



signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
