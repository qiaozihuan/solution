先考虑计算答案。

假定当前询问给的是 $b$ 和 $h$。

令整张图有 $p$ 个连通块。

容易发现在边权和固定的情况下答案只和连通块数量有关。那么无解就是 $p+h<n$ 了。

现在考虑有解的情况。假设我们知道所有可以连的边，那么我们就可以算出使原图有 $k$ 个连通块所需要的最小边权组成的集合 $S_k$，即 $S_k$ 中的和是最小的使得有 $k$ 个连通块的，显然 $S_k$ 只会比 $S_{k-1}$ 多一条边权大于 $\max S_{k-1}$ 的边。

我们贪心的想，对于一个 $k$，肯定要尽可能多的把 $S_k$ 中边权大于 $b$ 的替换为 $b$，这样显然可以使总和变小。令 $a_k$ 为 $S_k$ 的和。那么答案即为：
$$
\min_{i=n-h}^{m} \left( a_i + b \times (n-i) \right)
$$

由于 $a_i$ 是单调递增的，$b\times(n-i)$ 是单调递减的，所以整个式子有凸性，二分求解即可，这部分复杂度 $\mathcal{O}(q\log p)$。

那么问题就变为求原图有哪些边了。

我们可以用线段树加上树状数组解决。

具体地，把所有的点和修改的端点离散化，然后通过差分将矩阵打上标记。

先从上往下扫。

对于该行，假设扫到的是一个矩阵的加 $1$ 标记，设修改的是区间 $[l,r]$。

那么将树状数组的 $[l,r]$ 加 $1$，线段树的 $[l,r]$ 赋值为 $1$。

若标记为负，则只修改树状数组。

然后查询该行的点，如果对应的列没有被线段树打上标记，那么就直接与同一列上面的第一个点连一条边。

然后如果这个点没有被矩阵覆盖，即对应位置的树状数组上的值为 $0$，那么就把线段树上对应位置的值改为 $0$。

对于从左到右扫描同理。

最后讲一下求 $S_k$，类似于 Kruskal，将所有的边排序后合并即可。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
namespace yyh{
	int n,m,q;
	int x[200005],y[200005],bx[600005],by[600005];
	vector<int>gx[600005],gy[600005],cx[600005],cy[600005];
	int la[600005];
	struct matr{
		int p,q,r,s;
	}a[200005];
	struct edge{
		int x,y,w;
	};
	vector<edge>g;
	int lenx,leny;
	struct segmenttree{
		struct node{
			int val;
		}tree[2400005];
		void pushdown(int k){
			if(tree[k].val!=-1){
				tree[k<<1].val=tree[k].val;
				tree[k<<1|1].val=tree[k].val;
				tree[k].val=-1;
			}
		}
		void build(int k,int l,int r){
			tree[k].val=-1;
			if(l==r){
				tree[k].val=0;
				return;
			}
			int mid=(l+r)>>1;
			build(k<<1,l,mid);
			build(k<<1|1,mid+1,r);
		}
		void modify(int k,int l,int r,int ql,int qr,int d){
			if(ql>r||qr<l)return;
			if(ql<=l&&r<=qr){
				tree[k].val=d;
				return;
			}
			pushdown(k);
			int mid=(l+r)>>1;
			modify(k<<1,l,mid,ql,qr,d);
			modify(k<<1|1,mid+1,r,ql,qr,d);
		}
		void clear(int k,int l,int r,int x){
			if(l==r){
				tree[k].val=0;
				return;
			}
			pushdown(k);
			int mid=(l+r)>>1;
			if(x<=mid)clear(k<<1,l,mid,x);
			else clear(k<<1|1,mid+1,r,x);
		}
		int query(int k,int l,int r,int x){
			if(l==r)return tree[k].val;
			pushdown(k);
			int mid=(l+r)>>1;
			if(x<=mid)return query(k<<1,l,mid,x);
			return query(k<<1|1,mid+1,r,x);
		}
	}s;
	struct BIT{
		int q[600005],n;
		void init(){
			memset(q,0,sizeof(q));
		}
		int lowbit(int x){
			return x&(-x);
		}
		void add(int x,int d){
			for(int i=x;i<=n;i+=lowbit(i))q[i]+=d;
		}
		int ask(int x){
			int ans=0;
			while(x){
				ans+=q[x];
				x-=lowbit(x);
			}
			return ans;
		}
	}tr;
	struct dsu{
		int p[200005],si[200005];
		void init(){
			for(int i=1;i<=n;i++)p[i]=i,si[i]=1;
		}
		int find(int x){
			return x==p[x]?x:p[x]=find(p[x]);
		}
		bool merge(int x,int y){
			int fx=find(x),fy=find(y);
			if(fx==fy)return 0;
			if(si[fx]>si[fy])swap(fx,fy);
			p[fx]=fy;
			si[fy]+=si[fx];
			return 1;
		}
	}ds;
	ll ans[200005];
	bool cmp(edge x,edge y){
		return x.w<y.w;
	}
	int aw[200005];
	signed main(){
		cin>>n>>m>>q;
		if(n==0)return 0;
		for(int i=1;i<=n;i++){
			cin>>x[i]>>y[i];
			x[i]++;
			y[i]++;
			bx[i]=x[i];
			by[i]=y[i];
		}
		int cnt1=n,cnt2=n;
		for(int i=1;i<=m;i++){
			cin>>a[i].p>>a[i].q>>a[i].r>>a[i].s;
			a[i].p++;
			a[i].q++;
			a[i].r++;
			a[i].s++;
			bx[++cnt1]=a[i].p;
			bx[++cnt1]=a[i].r+1;
			by[++cnt2]=a[i].q;
			by[++cnt2]=a[i].s+1;
		}
		sort(bx+1,bx+cnt1+1);
		sort(by+1,by+cnt2+1);
		lenx=unique(bx+1,bx+cnt1+1)-bx-1;
		leny=unique(by+1,by+cnt2+1)-by-1;
		for(int i=1;i<=n;i++){
			x[i]=lower_bound(bx+1,bx+lenx+1,x[i])-bx;
			y[i]=lower_bound(by+1,by+leny+1,y[i])-by;
			gx[x[i]].push_back(i);
			gy[y[i]].push_back(i);
		}
		for(int i=1;i<=m;i++){
			int xx=lower_bound(bx+1,bx+lenx+1,a[i].p)-bx;
			int yy=lower_bound(by+1,by+leny+1,a[i].q)-by;
			cx[xx].push_back(i);
			cy[yy].push_back(i);
			xx=lower_bound(bx+1,bx+lenx+1,a[i].r+1)-bx;
			yy=lower_bound(by+1,by+leny+1,a[i].s+1)-by;
			cx[xx].push_back(-i);
			cy[yy].push_back(-i);
		}
		s.build(1,1,leny);
		tr.n=leny;
		for(int i=1;i<=lenx;i++){
			for(int t:cx[i]){
				int op=abs(t),si=(t<0?-1:1);
				int y1=lower_bound(by+1,by+leny+1,a[op].q)-by,y2=lower_bound(by+1,by+leny+1,a[op].s+1)-by;
				tr.add(y1,1*si);
				tr.add(y2,-1*si);
				if(si==1)s.modify(1,1,leny,y1,y2-1,1);
			}
			for(int k:gx[i]){
				int t=s.query(1,1,leny,y[k]);
				if(!t&&la[y[k]])g.push_back({k,la[y[k]],bx[x[k]]-bx[x[la[y[k]]]]});
				int tmp=tr.ask(y[k]);
				if(!tmp)s.clear(1,1,leny,y[k]);
				la[y[k]]=k;
			}
		}
		for(int i=1;i<=lenx;i++)la[i]=0;
		tr.init();
		tr.n=lenx;
		s.build(1,1,lenx);
		for(int i=1;i<=leny;i++){
			for(int t:cy[i]){
				int op=abs(t),si=(t<0?-1:1);
				int x1=lower_bound(bx+1,bx+lenx+1,a[op].p)-bx,x2=lower_bound(bx+1,bx+lenx+1,a[op].r+1)-bx;
				tr.add(x1,1*si);
				tr.add(x2,-1*si);
				if(si==1)s.modify(1,1,lenx,x1,x2-1,1);
			}
			for(int k:gy[i]){
				int t=s.query(1,1,lenx,x[k]);
				if(!t&&la[x[k]])g.push_back({k,la[x[k]],by[y[k]]-by[y[la[x[k]]]]});
				int tmp=tr.ask(x[k]);
				if(!tmp)s.clear(1,1,lenx,x[k]);
				la[x[k]]=k;
			}
		}
		sort(g.begin(),g.end(),cmp);
		int k=0;
		ds.init();
		for(auto t:g){
			int x=t.x,y=t.y,w=t.w;
			if(ds.merge(x,y)){
				k++;
				ans[k]=ans[k-1]+0ll+w;
				aw[k]=w;
				if(k==n-1)break;
			}
		}
		while(q--){
			int b,h;
			cin>>b>>h;
			if(k+h<n){
				cout<<-1<<endl;
				continue;
			}
			int p=upper_bound(aw+1,aw+k+1,b)-aw-1;
			if(b>aw[k])p=k;
			if(p+h<n){
				cout<<0ll+ans[n-h]+1ll*h*b<<endl;
				continue;
			}
			cout<<ans[p]+1ll*(n-p)*b<<endl;
		}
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
