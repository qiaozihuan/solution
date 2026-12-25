更简单的做法（？）可能本质相同。

快进到给定一棵树，单点翻转黑白，求每个点所有时刻包含它的黑色连通块大小的最大值。

正常进行线段树分治后，相当于每次合并 $x,y$ 所在的集合（保证不同），或者撤销上次合并，对于每个点，求出所有时刻它所在的集合大小的最大值。

这里不能直接给整个集合打 tag，因为撤销后标记如果不全部下传，就会污染到后面合并进来的子树。而如果全部下传复杂度就错了。

但是由于操作是撤销，每次断开的一定是最后被合并上的子树，考虑不打整棵树的 tag，转而打**这棵树以及排在前面的所有兄弟子树**的 tag。

![](https://cdn.luogu.com.cn/upload/image_hosting/3770ti4q.png)

这样，只需要额外维护并查集儿子的链表，下传时传到前一个兄弟子树和最后的儿子即可。

时间复杂度为 $O(n^2\log^2n)$，可以通过。

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();bool o=0;
	for(;ch<'0'||ch>'9';ch=gc())
		if(ch=='-')o=1;
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
	if(o)x=-x;
}
constexpr int _=2005;
void Max(int &x,int y){x<y&&(x=y);}
int n,ans[_];
std::basic_string<int>e[_];
long long a[_],b[_],c[_];
#define mid ((l+r)>>1)
std::basic_string<int>t[_<<2];
void Bld(int x,int l,int r){
	t[x].clear();if(l==r)return;
	Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);
}
void Chg(int x,int l,int r,int L,int R,int v){
	if(L<=l&&r<=R)return t[x]+=v,void();
	if(L<=mid)Chg(x<<1,l,mid,L,R,v);
	if(R>mid)Chg(x<<1|1,mid+1,r,L,R,v);
}
int fa[_],siz[_];
bool vis[_];
int Fnd(int x){return fa[x]==x?x:Fnd(fa[x]);}
struct node{int x,y;}st[_<<5];int tp;
int h[_],nxt[_],f[_];
void Pdn(int x){
	if(f[x])Max(f[h[x]],f[x]),Max(ans[x],f[x]),f[x]=0;
}
int Add(int x,int y){
	if(siz[x]>siz[y])std::swap(x,y);
	st[++tp]={x,y};
	fa[x]=y,siz[y]+=siz[x];
	Pdn(y);Pdn(x);
	nxt[x]=h[y];h[y]=x;f[y]=siz[y];
	return y;
}
void Del(){
	int x=st[tp].x,y=st[tp].y;
	Pdn(y);
	h[y]=nxt[x];
	Max(f[h[y]],f[x]);
	fa[x]=x;siz[y]-=siz[x];--tp;
}
void Qry(int x,int l,int r){
	int tmp=tp;
	for(int u:t[x]){
		int p=u;vis[u]=1;
		for(int v:e[u])if(vis[v])p=Add(p,Fnd(v));
	}
	if(l<r)Qry(x<<1,l,mid),Qry(x<<1|1,mid+1,r);
	for(;tp>tmp;)Del();
	for(int u:t[x])Max(ans[u],f[u]),f[u]=vis[u]=0;
}
struct P{
	long long p,q;
	bool operator < (const P&B)const{
		return (__int128)q*B.p<(__int128)p*B.q;
	}
};
std::vector<std::pair<std::pair<P,P>,int> >g;
void calc(int i,int j){
	long long p=a[i]*b[j]-a[j]*b[i];
	if(p==0){
		if(!a[i]&&!b[i]){
			if(c[i]>=0)t[1]+=i;
		}
		else{
			if(b[j]){
				if(b[j]>0){
					if(c[j]*b[i]<=c[i]*b[j])t[1]+=i;
				}
				else if(c[j]*b[i]>=c[i]*b[j])t[1]+=i;
			}
			else{
				if(a[j]>0){
					if(c[j]*a[i]<=c[i]*a[j])t[1]+=i;
				}
				else if(c[j]*a[i]>=c[i]*a[j])t[1]+=i;
			}
		}
	}
	else{
		long long x=c[j]*b[i]-c[i]*b[j],xx=p,y=c[i]*a[j]-c[j]*a[i],yy=p;
		if(p<0)x=-x,xx=-p,y=-y,yy=-p;
		if(!x)xx=1;
		if(!y)yy=1;
		if(b[j]){
			if((p<0)^(b[j]>=0))i=-i;
		}
		else if((p<0)^a[j]<0)i=-i;
		g.push_back({{{x,xx},{y,yy}},-i});
	}
}
void solve(int p){
	Bld(1,1,n);
	for(int i=1;i<=n;++i)siz[fa[i]=i]=1,vis[i]=0,f[i]=h[i]=nxt[i]=0;
	t[1]+=p;g.clear();
	for(int i=1;i<=n;++i)if(i^p)calc(i,p);
	std::sort(g.begin(),g.end());
	for(int i=0;i<(int)g.size();++i){
		int x=g[i].second;
		if(x<0)Chg(1,1,n,i+1,n,-x);
		else Chg(1,1,n,1,i+1,x);
	}
	tp=0;
	Qry(1,1,n);
}
int main(){
	rd(n);
	for(int i=1,u,v;i<n;++i)rd(u),rd(v),e[u]+=v,e[v]+=u;
	for(int i=1;i<=n;++i)rd(a[i]),rd(b[i]),rd(c[i]),ans[i]=!(!a[i]&&!b[i]&&c[i]<0);
	for(int i=1;i<=n;++i)if(a[i]||b[i])solve(i);
	for(int i=1;i<=n;++i)siz[fa[i]=i]=!(!a[i]&&!b[i]&&c[i]<0),vis[i]=0;
	for(int u=1;u<=n;++u)if(!a[u]&&!b[u]&&c[u]>=0){
		vis[u]=1;int p=u;
		for(int v:e[u])if(vis[v])p=Add(p,Fnd(v));
	}
	for(int i=1;i<=n;++i)Max(ans[i],siz[Fnd(i)]);
	for(int i=1;i<=n;++i)printf("%d\n",ans[i]);
}
```
:::
