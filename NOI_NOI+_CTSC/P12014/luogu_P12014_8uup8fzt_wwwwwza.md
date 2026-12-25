对于前三个操作，可以将每条边和每个点权出现的时间扔到线段树上，用线段树分治处理。

对于第四个操作，通过 $x$ 是 $u$ 的倍数的部分可以想出做法，设 $x=p\times u+r$，就可以将 $\prod_{j\in C_i} (a_j+x)=\prod_{j\in C_i} (a_j+p\times u+r)$ 就是一个关于 $u$ 的多项式。

当 $u$ 的次数大于等于 $v$ 时，就是 $u^v$ 的倍数，模出来就是 $0$，所以只需要维护多项式的前 $v$ 项即可。

对于多项式乘法，可以直接用 $O(v^2)$ 的卷积。

只需要对于每一个点维护一个多项式 $F_{r}$，表示当 $x\equiv r \pmod u$ 时的答案式子的前 $v$ 项的系数即可，答案就是 $\sum\limits_{i=0}^{v-1} F_{r,i}\times (x-r)^i$。

时间复杂度 $O(q\log quv^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,U,V,a[N],lst[N],mod=1;
int fa[N],siz[N];
set<pair<int,int> >sss;
map<pair<int,int>,int>mp;
bool id[N];
struct ques{
	int opt,x,y;
}q[N];
struct node{
	int u,v;
};
vector<node>num[N<<2],tree[N<<2];
void modify(int rt,int l,int r,int x,int y,int u,int d){
	if(x<=l&&r<=y){
		num[rt].push_back({u,d});
		return;
	}
	int mid=l+r>>1;
	if(x<=mid)modify(rt*2,l,mid,x,y,u,d);
	if(y>mid)modify(rt*2+1,mid+1,r,x,y,u,d);
}
void update(int rt,int l,int r,int x,int y,int u,int v){
	if(x<=l&&r<=y){
		tree[rt].push_back({u,v});
		return;
	}
	int mid=l+r>>1;
	if(x<=mid)update(rt*2,l,mid,x,y,u,v);
	if(y>mid)update(rt*2+1,mid+1,r,x,y,u,v);
}
int find(int x){
	if(fa[x]==x)return x;
	return find(fa[x]);
}
int add(int x,int y){
	x+=y;
	if(x>=mod)x-=mod;
	return x;
}
int del(int x,int y){
	x-=y;
	if(x<0)x+=mod;
	return x;
}
struct poly{
	int f[4];
}val[N][10],res[10];
poly operator +(poly a,poly b){
	poly c;
	for(int i=0;i<4;i++)c.f[i]=add(a.f[i],b.f[i]);
	return c;
}
poly operator -(poly a,poly b){
	poly c;
	for(int i=0;i<4;i++)c.f[i]=del(a.f[i],b.f[i]);
	return c;
}
poly operator *(poly a,poly b){
	poly c;
	for(int i=0;i<4;i++)c.f[i]=0;
	for(int i=0;i<4;i++){
		for(int j=0;i+j<4;j++)c.f[i+j]=add(c.f[i+j],a.f[i]*b.f[j]%mod);
	}
	return c;
}
int top_poly=0,top=0;
struct stack_poly{
	int u[N];
	poly res[N][10];
}st_poly;
struct stack_fa{
	int u,v,fa,siz;
	poly ff[10];
}st[N];
int ksm(int a,int b){
	int sum=1;
	while(b--)sum=sum*a%mod;
	return sum;
}
void solve(int rt,int l,int r){
	poly res_[10],cnt;
	for(int i=0;i<U;i++)res_[i]=res[i];
	int top_poly_=top_poly,top_=top;
	for(int p=0;p<num[rt].size();p++){
		int u=find(num[rt][p].u),d=num[rt][p].v;
		st_poly.u[++top_poly]=u;
		for(int i=0;i<U;i++){
			st_poly.res[top_poly][i]=val[u][i];
			cnt.f[0]=d+i,cnt.f[1]=1,cnt.f[2]=0,cnt.f[3]=0;
			res[i]=res[i]-val[u][i];
			val[u][i]=val[u][i]*cnt;
			res[i]=res[i]+val[u][i];
		}
	}
	for(int p=0;p<tree[rt].size();p++){
		int u=find(tree[rt][p].u),v=find(tree[rt][p].v);
		if(u==v)continue;
		if(siz[u]<siz[v])swap(u,v);
		st[++top]={u,v,fa[v],siz[u]};
		for(int i=0;i<U;i++){
			st[top].ff[i]=val[u][i];
			res[i]=res[i]-val[v][i]-val[u][i];
			val[u][i]=val[u][i]*val[v][i];
			res[i]=res[i]+val[u][i];
		}
		fa[v]=u,siz[u]+=siz[v];
	}
	if(l==r){
		int x=q[l].x,ans=0;
		for(int i=0;i<V;i++)ans=(ans+res[x%U].f[i]*ksm(x-x%U,i)%mod)%mod;
		if(id[l])cout <<ans<<"\n";
	}else{
		int mid=l+r>>1;
		solve(rt*2,l,mid);
		solve(rt*2+1,mid+1,r);
	}
	while(top>top_){
		int u=st[top].u,v=st[top].v;
		fa[v]=st[top].fa,siz[u]=st[top].siz;
		for(int i=0;i<U;i++)val[u][i]=st[top].ff[i];
		top--;
	}
	while(top_poly>top_poly_){
		for(int i=0;i<U;i++){
			val[st_poly.u[top_poly]][i]=st_poly.res[top_poly][i];
		}
		top_poly--;
	}
	for(int i=0;i<U;i++)res[i]=res_[i];
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >>n>>m>>U>>V;
	for(int i=1;i<=V;i++)mod*=U;
	for(int i=1;i<=n;i++)lst[i]=1;
	for(int i=1;i<=n;i++)cin >>a[i];
	for(int i=1;i<=m;i++){
		cin >>q[i].opt>>q[i].x;
		if(q[i].opt!=4)cin >>q[i].y;
		else id[i]=1;
		if(q[i].opt==3){
			modify(1,1,m,lst[q[i].x],i,q[i].x,a[q[i].x]);
			lst[q[i].x]=i+1,a[q[i].x]=q[i].y;
		}
		if(q[i].opt<=2&&q[i].x>q[i].y)swap(q[i].x,q[i].y);
		if(q[i].opt==1){
			mp[make_pair(q[i].x,q[i].y)]=i;
			sss.insert(make_pair(q[i].x,q[i].y));
		}
		if(q[i].opt==2){
			update(1,1,m,mp[make_pair(q[i].x,q[i].y)],i,q[i].x,q[i].y);
			sss.erase(make_pair(q[i].x,q[i].y));
		}
	}
	for(int i=1;i<=n;i++){
		fa[i]=i,siz[i]=1;
		for(int j=0;j<U;j++)val[i][j].f[0]=1,res[j]=res[j]+val[i][j];
	}
	for(int i=1;i<=n;i++)if(lst[i]!=m+1){
		modify(1,1,m,lst[i],m,i,a[i]);
	}
	for(set<pair<int,int> >::iterator it=sss.begin();it!=sss.end();it++){
		update(1,1,m,mp[*it],m,(*it).first,(*it).second);
	}
	solve(1,1,m);
	return 0;
}
```
