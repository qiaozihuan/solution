### 紫题又有异或？那我们必定要考虑线性基啦！

### 询问：
这道题询问的是是否能找到异或出来相同的数。那线性基中的数可以表示出来所有的数，那一旦有可以被表示出来的多余的数就肯定有可以异或出来相同的数啦！

那我们发现，因为 $0\leq v_{i},z <2^{30}$ 所以线性基只会存 30 个数。所以对距离大于 30 的两个点，我们直接开开心心地输出 YES 就行了。

那对小于 30 的两个点那？距离如此小，我们直接暴力枚举，暴力插入线性基就行了。

### 修改：
对修改有怎么办呢？首先树上修改，我们立马想到树链剖分。我们在用一个线段树维护此位是否有修改就行了。在查询时看此点被什么修改。

### 代码：
```cpp
#include<bits/stdc++.h> 
using namespace std;
string s;
int n,q,c,o=0,k,add[400005],t,gi[100005],in[100005],top[100005],ai[100005],LCA,di[100005],sz[100005],fa[100005][30],lg[100005],hs[100005],a,b,ans;
vector<int>vi[100005];
struct node{
	int bi[65];
	node(){
		for(int i=0;i<=30;i++){
			bi[i]=0;
		}
	}
};
node operator + (node a,int b){
	bool isit=false;
	for(int i=30;i>=0;i--){
		if(b&(1ll<<i)){
			if(a.bi[i]){
				b^=a.bi[i];
			}
			else{
				a.bi[i]=b;
				isit=true;
				break;
			}
		}
	}
	if(!isit){
		a.bi[60]=-9999;
	}
	return a;
}
void dfs(int x){
	int mx=0;
	sz[x]=1;
	di[x]=di[fa[x][0]]+1;
	for(int i=1;i<=lg[di[x]]-1;i++){
		fa[x][i]=fa[fa[x][i-1]][i-1];
	}
	for(int i=0;i<vi[x].size();i++){
		int v=vi[x][i];
		if(v==fa[x][0]){
			continue;
		}
		fa[v][0]=x;
		dfs(v);
		sz[x]+=sz[v];
		if(sz[v]>mx){
			mx=sz[v];
			hs[x]=v;
		}
	}
}
void dfs2(int x,int y){
	top[x]=y;
	in[x]=++o;
	if(hs[x]){
		dfs2(hs[x],y);
	}
	for(int i=0;i<vi[x].size();i++){
		int v=vi[x][i];
		if(v==fa[x][0]||v==hs[x]){
			continue;
		}
		dfs2(v,v);
	}
}
int lca(int x,int y){
	int ox=x,oy=y;
	if(di[x]<di[y]){
		swap(x,y);
	}
	while(di[x]>di[y]){
		x=fa[x][lg[di[x]-di[y]]-1];
	}
	if(x==y){
		return x;
	}
	for(int i=lg[di[x]]-1;i>=0;i--){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
void update(int l,int r,int rt,int x,int y,int k){
	if(x<=l&&r<=y){
		add[rt]^=k;
		return;
	}
	if(l>y||r<x){
		return;
	}
	int mid=(l+r)/2;
	update(l,mid,rt*2,x,y,k);
	update(mid+1,r,rt*2+1,x,y,k);
}
int query(int l,int r,int rt,int x){
	if(l<=x&&x<=r){
		k^=add[rt];
	}
	if(l==x&&r==x){
		return gi[l]^k;
	}
	if(!(l<=x&&x<=r)){
		return 0;
	}
	int mid=(l+r)/2;
	return query(l,mid,rt*2,x)+query(mid+1,r,rt*2+1,x);
}
void uptree(int x,int y,int k){
	while(top[x]!=top[y]){
		if(di[top[x]]<di[top[y]]){
			swap(x,y);
		}
		update(1,n,1,in[top[x]],in[x],k);
		x=fa[top[x]][0];
	}
	if(in[x]>in[y]){
		swap(x,y);
	}
	update(1,n,1,in[x],in[y],k);
}
signed main(){
	memset(sz,0,sizeof(sz));
	memset(fa,0,sizeof(fa));
	memset(di,0,sizeof(di));
	for(int i=1;i<=100000;i++){
		lg[i]=lg[i-1]+((1ll<<lg[i-1])==i);
	}
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>ai[i];
	}
	for(int i=1;i<n;i++){
		cin>>a>>b;
		vi[a].push_back(b);
		vi[b].push_back(a);
	}
	di[0]=-1;
	dfs(1);
	dfs2(1,1);
	for(int i=1;i<=n;i++){
		gi[in[i]]=ai[i];
	}
	while(q--){
		cin>>s>>a>>b;
		if(s=="Query"){
			bool yep=false;
			LCA=lca(a,b);
			if(di[a]-di[LCA]+di[b]-di[LCA]>31){
				cout<<"YES"<<endl;
				continue;
			}
			node t;
			for(int i=0;i<=63;i++){
				t.bi[i]=0;
			}
			while(a!=LCA){
				k=0;
				t=t+query(1,n,1,in[a]);
				if(t.bi[60]==-9999){
					cout<<"YES"<<endl;
					yep=true;
					break;
				}
				a=fa[a][0];
			}
			if(yep)continue;
			while(b!=LCA){
				k=0;
				t=t+query(1,n,1,in[b]);
				if(t.bi[60]==-9999){
					cout<<"YES"<<endl;
					yep=true;
					break;
				}
				b=fa[b][0];
			}
			if(yep)continue;
			k=0;
			t=t+query(1,n,1,in[LCA]);
			if(t.bi[60]==-9999){
				cout<<"YES"<<endl;
				yep=true;
			}
			if(yep)continue;
			cout<<"NO"<<endl;
		}
		else{
			cin>>c;
			uptree(a,b,c);
		}
	} 
} 
```
