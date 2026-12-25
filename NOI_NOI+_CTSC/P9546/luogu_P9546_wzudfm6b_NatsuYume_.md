挺好的 CNOI 风格数据结构练手题。

首先显然是要看对于一个固定的序列怎么做。但是发现环还是太困难了，于是先考虑链，并且从一个端点出发。

容易发现此时当链长（边数）为奇数时先手必胜，否则后手必胜。因为此时双方的策略都是每次把走过的边变成 $0$，否则对方往回走并把边设成 $0$ 就赢了。

并且还可以类似地得到，从链中间开始的情况也是类似的。只用考虑两个方向分别有多少边。只要其中有一边有

那么首先就能得到，若当前环长为奇数，那么先手一定会把一条边变成 $0$ 然后变成上述情况。

否则，既然没有 $0$，那就考虑有 $1$ 的情况。那么此时 $1$ 的边是不能经过的。那么就变成了链的情况。

但是如果没有 $1$ 怎么办？这里的结论是：**所有边权为最小值的边都是不能经过的。**

证明可以考虑另外一个结论：**如果一方使得边权最小值减少了，那么整个过程中所有最小值变小的操作都是他做的。**

考虑反证，如果后面一次最小值变小不是他做的，那也就是说他不能经过刚才经过的边。那这样就变成了一个长为奇数的链的情况，对方就必胜了。于是得证。

于是可以将边权为最小值的边全部断掉，把问题放到剩下的若干个链上，根据上面链的结论做即可。

回到原题，还套了个数据结构，只需要维护上述最小值以及每个段长度等信息即可。这部分是简单的，建议自己实现。这里提供一份实现得比较臭的代码参考。复杂度 $O(n\log n)$。

code：

```cpp
bool Mbe;
int n,m,a[N],c[N],rt[N<<2];
set<int> st[N<<2];
struct SGT{
	int cur,tr[M],ls[M],rs[M];
	il void up(int u){
		tr[u]=tr[ls[u]]+tr[rs[u]];
	}
	void upd(int l,int r,int &u,int x,int y){
		if(!u){
			u=++cur;
		}
		if(l==r){
			tr[u]=y;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid){
			upd(l,mid,ls[u],x,y);
		}else{
			upd(mid+1,r,rs[u],x,y);
		}
		up(u);
	}
	int qry(int l,int r,int u,int x,int y){
		if(!u||r<x||l>y){
			return 0;
		}
		if(l>=x&&r<=y){
			return tr[u];
		}
		int mid=(l+r)>>1;
		return qry(l,mid,ls[u],x,y)+qry(mid+1,r,rs[u],x,y);
	}
}T;
struct Sgt{
	int tr[N<<2];
	il void up(int u){
		tr[u]=min(tr[u<<1],tr[u<<1|1]);
	}
	void bld(int l,int r,int u){
		if(l==r){
			tr[u]=a[l];
			return;
		}
		int mid=(l+r)>>1;
		bld(l,mid,u<<1),bld(mid+1,r,u<<1|1);
		up(u);
	}
	void upd(int l,int r,int u,int x,int y){
		if(l==r){
			tr[u]=y;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid){
			upd(l,mid,u<<1,x,y);
		}else{
			upd(mid+1,r,u<<1|1,x,y);
		}
		up(u);
	}
	int qry(int l,int r,int u,int x,int y){
		if(r<x||l>y||x>y){
			return inf;
		}
		if(l>=x&&r<=y){
			return tr[u];
		}
		int mid=(l+r)>>1;
		return min(qry(l,mid,u<<1,x,y),qry(mid+1,r,u<<1|1,x,y));
	}
}R;
il void del(int x,int y){
	auto it=st[y].lower_bound(x);
	if(c[x]){
		T.upd(1,n,rt[y],x,c[x]=0);
	}
	if(it!=--st[y].end()){
		int t=*next(it);
		if(c[t]){
			T.upd(1,n,rt[y],t,c[t]=0);
		}
	}
	if(it!=st[y].begin()&&it!=--st[y].end()){
		int l=*prev(it),r=*next(it);
		if((r-l)&1){
			T.upd(1,n,rt[y],r,c[r]=(r-l)/2+1);
		}
	}
	st[y].erase(x);
}
il void add(int x,int y){
	auto it=st[y].insert(x).fi;
	if(it!=--st[y].end()){
		int t=*next(it);
		if(c[t]){
			T.upd(1,n,rt[y],t,c[t]=0);
		}
		if((t-x)&1){
			T.upd(1,n,rt[y],t,c[t]=(t-x)/2+1);
		}
	}
	if(it!=st[y].begin()){
		int t=*prev(it);
		if((x-t)&1){
			T.upd(1,n,rt[y],x,c[x]=(x-t)/2+1);
		}
	}
}
void Yorushika(){
	read(n,m);
	rep(i,1,n){
		read(a[i]);
		add(i,a[i]);
	}
	R.bld(1,n,1);
	while(m--){
		int op,x,y;read(op,x,y);
		if(op==1){
			R.upd(1,n,1,x,y);
			del(x,a[x]),add(x,a[x]=y);
		}else{
			int t=R.qry(1,n,1,x,y);
			if(((y-x+1)&1)&&t){
				printf("%d\n",y-x+1);
				continue;
			}
			int l=*st[t].lower_bound(x),r=*--st[t].upper_bound(y);
			int ans=(y-x+1)-T.qry(1,n,rt[t],l+1,r);
			int len=l-x+y-r;
			ans-=len&1?0:len/2+1;
			printf("%d\n",ans);
		}
	}
}
bool Med;
signed main(){
	cerr<<(&Mbe-&Med)/1048576.0<<'\n';
	int t=1;
	//read(t);
	while(t--){
		Yorushika();
	}
}
```
