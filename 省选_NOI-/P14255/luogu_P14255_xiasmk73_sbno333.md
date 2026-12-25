赛时没写完线段树，只写了去掉线段树的版本导致 $28$。

注意到操作 $1$ 很奇怪，尝试思考性质，发现根据操作一不能删掉任意集合的列车，而会导致若大区间被删除，其包含的所有区间也一定被删除。

无解当且仅当从 $1$ 到 $n$ 的区间被删过。

因此我们删除只需要保留每一个不被包含的区间。

考虑维护以 $x$ 为起点，有哪些终点列车。

显然是一个后缀。

于是设 $z_x$ 表示 $x$ 为起点，最近的终点存在列车。

对于包含在这些区间里并的点，它们的 $z$ 显然单调不降。

于是我们不维护这些区间了，只维护它们的并，为了方便，所以维护它们并的补集，并查集维护，每次添加区间暴力干掉上一个新被包含在并的点。

对于 $z$ 就是区间和 $r+1$ 取最大值。

考虑询问。

发现从 $u$ 到 $v$ 只需要经过一趟列车，因为如果需要两趟，那么这两趟列车的并一定存在，并且价格不劣。

那就是找到最短列车包含 $l,r$。

考虑存在 $l$ 直达 $r$ 当且仅当 $l$ 不在并里或者 $z_l\le r$。

剩下的就是枚举 $1\le i\le l$，如果在并里并且 $z_i>r$，那么就和 $p_{z_i}-p_i$ 取最小值，否则和 $p_r-p_i$ 取最小值。

对于并之外的，直接借用上面的并查集跳到 $l$ 上一个不在集合里的即可。

对于在并里的，考虑 $z$ 是单调不降的，二分找到第一个大于 $r$ 的，前面就是 $p_r$ 减去上一个下标的 $p$。

后面的线段树上似乎难以维护。

注意到操作的取最大值很烦，考虑根据单调性，跑线段树上二分，转化成区间赋值。

考虑这时候如果一个区间 $l$ 到 $r$ 的 $z$ 全赋值为 $x$，那么这个区间 $p_{z_i}-p_i$ 的最小值就是 $p_x-p_r$。

所以能在线段树上维护。

所以线段树懒标记就是区间赋值，维护线段树二分用的本区间最后一个在集合里的数的 $z$ 以及在集合中的区间的 $p_{z_i}-p_i$ 最小值。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int fa[100009];
int getfa(int t){
	if(t==fa[t]){
		return t;
	}
	
	return fa[t]=getfa(fa[t]);
}
int p[100009];
struct st{
	int l,r;
	int ans;
	int sum;
	int laz;
}f[400009];
void pushdown(int t){
	if(f[t].l==f[t].r){
		f[t].laz=0;
		return;
	}
	if(!f[t].laz){
		return;
	}
	f[2*t].laz=f[t].laz;
	f[2*t].ans=f[t].laz;
	f[2*t].sum=p[f[t].laz]-p[f[2*t].r];
	f[2*t+1].laz=f[t].laz;
	f[2*t+1].ans=f[t].laz;
	f[2*t+1].sum=p[f[t].laz]-p[f[2*t+1].r];
	f[t].laz=0;
}
void pushup(int t){
	pushdown(t);
	if(f[t].l==f[t].r){
		return;
	}
	if(f[2*t+1].ans!=-1)
	f[t].ans=f[2*t+1].ans;
	else
	f[t].ans=f[2*t].ans;
	f[t].sum=min(f[2*t].sum,f[2*t+1].sum);
}
void build(int t,int l,int r){
	f[t].l=l;
	f[t].r=r;
	if(l==r){
		f[t].laz=0;
		f[t].sum=1e16;
		f[t].ans=-1;
		return;
	}
	int mid;
	mid=l+r;
	mid>>=1;
	build(2*t,l,mid),build(2*t+1,mid+1,r);
	pushup(t);
}
void jh(int t,int x,int g){
	pushdown(t);
	
	if(f[t].l==f[t].r){
		f[t].sum=p[g]-p[x];
		f[t].ans=g;
		return;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(x<=mid){
		jh(2*t,x,g);
	}else{
		jh(2*t+1,x,g);
	}
	pushup(t);
}
void fz(int t,int l,int r,int k){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		f[t].laz=k;
		f[t].ans=k;
		f[t].sum=p[k]-p[r];
		return;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		fz(2*t,l,r,k);
	}else if(l>mid){
		fz(2*t+1,l,r,k);
	}else{
		fz(2*t,l,mid,k),fz(2*t+1,mid+1,r,k);
	}
	pushup(t);
}
int ef(int t,int k){
	pushdown(t);
	if(f[t].l==f[t].r){
		if(f[t].ans<k){
			return 1e16;
		}else{
			return f[t].l;
		}
	}
	if(f[2*t].ans>=k){
		return ef(2*t,k);
	}else{
		return ef(2*t+1,k);
	}
}
int mi(int t,int l,int r){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		return f[t].sum;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		return mi(2*t,l,r);
	}else if(l>mid){
		return mi(2*t+1,l,r);
	}else{
		return min(mi(2*t,l,mid),mi(2*t+1,mid+1,r));
	}
}
int query(int t,int x){
	pushdown(t);
	if(f[t].l==f[t].r){
		return f[t].ans;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(x<=mid){
		return query(2*t,x);
	}else{
		return query(2*t+1,x);
	}
}
void _main(){
	int n,q;
	cin>>n>>q;
	memset(f,0,sizeof(f));
	memset(fa,0,sizeof(fa));
	memset(p,0,sizeof(p));
	p[n+1]=1e16;
	for(int i=1;i<=n;i++){
		fa[i]=i;
		cin>>p[i];
	}
	build(1,1,n+1);
	while(q--){
		int o;
		cin>>o;
		if(o==1){
			int l,r;
			cin>>l>>r;
			int g;
			g=r+1;
			g=ef(1,r+1);
			if(g>=r+1){
				g=r+1;
			}
			if(g>l){
				fz(1,l,g-1,r+1);
			}
			int c;
			c=getfa(r);
			
			while(c>=l){
				fa[c]=c-1;
				jh(1,c,r+1);
				c=getfa(c);
				
			}
		}else{
			int l,r;
			cin>>l>>r;
			if(query(1,1)==n+1){
				cout<<-1<<endl;
				continue;
			}
			if(fa[l]==l){
				cout<<p[r]-p[l]<<endl;
				continue;
			}
			if(query(1,l)<=r){
				cout<<p[r]-p[l]<<endl;
				continue;
			}
			
			int ans;
			ans=1e16;
			int c;
			c=getfa(l);
			if(c){
				ans=p[r]-p[c];
			} 
			int g;
			g=l;
			g=ef(1,r);
			if(g>=l){
				g=l;
			}
			ans=min(ans,mi(1,g,l));
			if(g>=2)
			ans=min(p[r]-p[g-1],ans);
			cout<<ans<<endl;
		}
	}
}
signed main(){
	//freopen("train3.in","r",stdin);
	//freopen("train.out","w",stdout);
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
