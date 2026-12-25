单 $\log$ 为什么这么慢？

前 $k$ 小的套路是，对于每一个点找到最优的，放进堆里，每次取最小的，然后拓展（第二优、第三优。。。）。

这个题，我们可以用主席树轻松找到每个点最优的。问题在怎么在线找到次优的。因为主席树有依赖关系，不能直接删除最优的。但是我们可以每次删除时，新建一条根节点到叶子的链，这样就不会影响其他的了。

注意 $y$ 相等时要钦定一个顺序，其实直接排序不去重即可。主席树要先建完再删除。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2.5e5+5;
#define ll long long
const ll inf=1ll<<40;
int n,k,root1[N],root2[N],tot;
struct node{int x,y;}a[N],w[N];
inline bool cmp(node x,node y){return x.x<y.x;}
struct Tree{
	int ls,rs;
	ll v;
}t[N*100];
#define mid ((l+r)>>1)
void change(int &p,int l,int r,int x,ll v){
	t[++tot]=t[p],p=tot;
	t[p].v=min(t[p].v,v);
	if(l<r){
		if(x<=mid) change(t[p].ls,l,mid,x,v);
		else change(t[p].rs,mid+1,r,x,v);
	}
}
struct po{
	ll res;
	int i,op;
	inline bool operator<(po y)const{return res>y.res;}
};
priority_queue<po> hp;
ll query(int p,int l,int r,int lt,int rt){
	if(!p||(lt<=l&&r<=rt)||t[p].v==inf) return t[p].v;
	ll ans=inf;
	if(lt<=mid) ans=query(t[p].ls,l,mid,lt,rt);
	if(mid<rt&&t[t[p].rs].v<ans) ans=min(ans,query(t[p].rs,mid+1,r,lt,rt));
	return ans;
}
void del(int &p,int l,int r,int lt,int rt,ll v){
	t[++tot]=t[p],p=tot;
	if(l==r) return t[p].v=inf,void();
	if(lt<=mid&&(rt<=mid||(lt<=l&&t[t[p].ls].v==v)||(r<=rt&&t[t[p].rs].v!=v))) del(t[p].ls,l,mid,lt,rt,v);
	else del(t[p].rs,mid+1,r,lt,rt,v);
	t[p].v=min(t[t[p].ls].v,t[t[p].rs].v);
}
inline ll getl(int i){
	if(a[i].y==1) return inf;
	ll res=query(root1[i],1,n,1,a[i].y-1);
	del(root1[i],1,n,1,a[i].y-1,res);
	return res+a[i].x+w[a[i].y].x;
}
inline ll getr(int i){
	if(a[i].y==n) return inf;
	ll res=query(root2[i],1,n,a[i].y+1,n);
	del(root2[i],1,n,a[i].y+1,n,res);
	return res+a[i].x-w[a[i].y].x;
}
int main(){
	read(n),read(k);
	for(int i=1;i<=n;++i) read(a[i].x),read(a[i].y);
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;++i) w[i]={a[i].y,i};
	sort(w+1,w+n+1,cmp);
	for(int i=1;i<=n;++i) a[w[i].y].y=i;
	t[0].v=inf;
	for(int i=1;i<=n;++i){
		change(root1[i]=root1[i-1],1,n,a[i].y,-a[i].x-w[a[i].y].x);
		change(root2[i]=root2[i-1],1,n,a[i].y,-a[i].x+w[a[i].y].x);
	}
	for(int i=1;i<=n;++i){
		hp.push((po){getl(i),i,1});
		hp.push((po){getr(i),i,2});
	}
	while(k--){
		po u=hp.top();hp.pop();
		print(u.res),pc('\n');
		if(u.op==1) hp.push((po){getl(u.i),u.i,1});
		else hp.push((po){getr(u.i),u.i,2});
	}
	flush();
	return 0;
}
```
