板板题。

因为只有删边操作，所以对于每个询问，对应的和有单调性，因此考虑二分。

而又因为是多组询问，所以考虑整体二分。

删边不好维护，那么正难则反，时间倒流一下，用可撤销并查集维护点权和即可。

复杂度 $\mathcal{O}(n\log^2 n)$。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
namespace yyh{
	int n,m,d,s,a[200005];
	struct dsu{
		int p[200005],si[200005],val[200005];
		void init(){
			for(int i=1;i<=n;i++){
				si[i]=1;
				p[i]=i;
				val[i]=a[i];
			}
		}
		int find(int x){
			return p[x]==x?x:find(p[x]);
		}
		int top;
		pair<int,int>s[200005];
		void merge(int x,int y){
			x=find(x);
			y=find(y);
			if(x==y)return;
			if(si[x]>si[y])swap(x,y);
			top++;
			s[top]={x,y};
			p[x]=y;
			si[y]+=si[x];
			val[y]+=val[x];
		}
		void back(){
			int x=s[top].first,y=s[top].second;
			top--;
			if(y<0){
				val[x]+=y;
				return;
			}
			p[x]=x;
			si[y]-=si[x];
			val[y]-=val[x];
		}
		void add(int x,int d){
			val[find(x)]+=d;
			s[++top]={find(x),-d};
		}
		int get(int x){
			return val[find(x)];
		}
	}ds,tt;
	struct node{
		int op,x,y;
	}mo[200005];
	map<int,bool>ma[200005];
	int xx[200005],yy[200005];
	struct ques{
		int x,y,z,id;
	}qu[200005];
	int ans[200005];
	void solve(int l,int r,vector<int>g){
		if(l==r){
			for(int x:g)ans[x]=l-1;
			return;
		}
		int mid=(l+r)>>1;
		vector<int>lg,rg;
		int c1=ds.top;
		for(int i=r;i>mid;i--){
			if(mo[i].op==2)ds.add(mo[i].x,mo[i].y);
			else ds.merge(mo[i].x,mo[i].y);
		}
		for(int x:g){
			int w1=ds.get(qu[x].x),w2=ds.get(qu[x].y);
			if(w1+w2>=qu[x].z)rg.push_back(x);
			else lg.push_back(x);
		}
		solve(l,mid,lg);
		while(ds.top>c1)ds.back();
		solve(mid+1,r,rg);
	}
	signed main(){
		cin>>n>>m>>d>>s;
		if(n==0)return 0;
		for(int i=1;i<=n;i++)cin>>a[i];
		tt.init();
		for(int i=1;i<=m;i++)
			cin>>xx[i]>>yy[i],tt.merge(xx[i],yy[i]);
		for(int i=1;i<=d;i++){
			cin>>mo[i].op>>mo[i].x>>mo[i].y;
			if(mo[i].op==1)ma[mo[i].x][mo[i].y]=1;
			else a[mo[i].x]-=mo[i].y;
		}
		ds.init();
		for(int i=1;i<=m;i++)
			if(!ma[xx[i]][yy[i]]&&!ma[yy[i]][xx[i]])ds.merge(xx[i],yy[i]);
		vector<int>g;
		for(int i=1;i<=s;i++){
			cin>>qu[i].x>>qu[i].y>>qu[i].z;
			qu[i].id=i;
			int w1=tt.get(qu[i].x),w2=tt.get(qu[i].y);
			if(w1+w2<qu[i].z){
				ans[i]=-1;
				continue;
			}
			w1=ds.get(qu[i].x),w2=ds.get(qu[i].y);
			if(w1+w2>=qu[i].z){
				ans[i]=d;
				continue;
			}
			g.push_back(i);
		}
		solve(1,d,g);
		for(int i=1;i<=s;i++)cout<<ans[i]<<endl;
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	cerr<<"Time: "<<(double)clock()<<"ms";
	return 0;
}
```

:::
