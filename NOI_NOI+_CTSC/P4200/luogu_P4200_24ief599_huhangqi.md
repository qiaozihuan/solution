首先这个两维的位置完全就是干扰，直接离散化即可。

然后就是如何处理问题，我们发现每当有一只鸟飞到一个位置，就需要得到这个位置的最大武力值和鸟的数量，同时将自己的数值传入其中。

那么这直接暴力跑肯定超时。

那么比较明显的是，对于这种需要大量修改的情况，我们可以使用懒惰标记不断下传，那么我们明显可以建立平衡树，对值进行修改和查询。

那么我们直接以每个鸟为节点，每个位置存储一个根，最后在平衡树上修改即可。

我这边使用的是 fhq-treap，用下标来建树，这样可以防止删除的鸟错误。

处理出每棵树的大小和最大值，下传标记即可。

还需要注意的是标记可能没有传完，需要在最后全部传一遍。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=4e5+5;
int n,m,w[N],v[N],cnt,x[N],y[N],res1[N],res2[N];
pair<int,int> xx[N],yy[N],tmp[N];
struct TH{
	int rt[N],val[N],c[N],ch[N][2],id,siz[N],mx[N],tag1[N],tag2[N];
	void pushdown(int p){
		if(tag1[p]){
			res1[p]=max(res1[p],tag1[p]);
			if(ch[p][0])tag1[ch[p][0]]=max(tag1[ch[p][0]],tag1[p]);
			if(ch[p][1])tag1[ch[p][1]]=max(tag1[ch[p][1]],tag1[p]);
			tag1[p]=0;
		}
		if(tag2[p]){
			res2[p]=max(res2[p],tag2[p]);
			if(ch[p][0])tag2[ch[p][0]]=max(tag2[p],tag2[ch[p][0]]);
			if(ch[p][1])tag2[ch[p][1]]=max(tag2[p],tag2[ch[p][1]]);
			tag2[p]=0;
		}
	}
	pair<int,int> split(int p,int v){
		if(!p)return {0,0};
		pushdown(p);
		if(p<=v){
			auto tmp=split(ch[p][1],v);
			ch[p][1]=tmp.first;
			pushup(p);
			return {p,tmp.second};
		}
		else {
			auto tmp=split(ch[p][0],v);
			ch[p][0]=tmp.second;
			pushup(p);
			return {tmp.first,p};
		}
	}
	void pushup(int p){
		mx[p]=max(mx[ch[p][0]],max(mx[ch[p][1]],val[p]));
		siz[p]=siz[ch[p][0]]+siz[ch[p][1]]+1;
	}
	int merge(int u,int v){
		if(!u||!v)return u|v;
		if(c[u]<c[v]){
			pushdown(u);
			ch[u][1]=merge(ch[u][1],v);
			pushup(u);
			return u;
		}
		else {
			pushdown(v);
			ch[v][0]=merge(u,ch[v][0]);
			pushup(v);
			return v;
		}
	}
	void insert(int x,int v){
		id++;
		c[id]=rand();
		val[id]=v;
		mx[id]=v;
		siz[id]=1;
		add(id,x,v);
	}
	void del(int x,int p,int v){
		auto a=split(rt[x],p);
		auto b=split(a.first,p-1);
		rt[x]=merge(b.first,a.second);
		siz[p]=1;
		tag1[p]=tag2[p]=0;
	}
	void add(int p,int x,int v){
		if(rt[x]){
			pushdown(rt[x]);
			pushup(rt[x]);
			res1[p]=max(res1[p],mx[rt[x]]);
			tag1[rt[x]]=max(tag1[rt[x]],v);
		}
		auto a=split(rt[x],p);
		rt[x]=merge(a.first,merge(p,a.second));
		tag2[rt[x]]=max(tag2[rt[x]],siz[rt[x]]);
	}
	void query(int p){
		if(!p)return;
		pushdown(p);
		query(ch[p][0]);
		query(ch[p][1]);
		pushup(p);
	}
}tp;
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>w[i]>>xx[i].first>>xx[i].second;
		tmp[++cnt]=xx[i];
	}
	cin>>m;
	for(int i=1;i<=m;i++){
		cin>>v[i]>>yy[i].first>>yy[i].second;
		tmp[++cnt]=yy[i];
	}
	sort(tmp+1,tmp+cnt+1);
	cnt=unique(tmp+1,tmp+cnt+1)-tmp-1;
	for(int i=1;i<=n;i++)x[i]=lower_bound(tmp+1,tmp+cnt+1,xx[i])-tmp;
	for(int i=1;i<=m;i++)y[i]=lower_bound(tmp+1,tmp+cnt+1,yy[i])-tmp;
	for(int i=1;i<=n;i++)tp.insert(x[i],w[i]);
	for(int i=1;i<=m;i++){
		if(x[v[i]]==y[i])continue;
		tp.del(x[v[i]],v[i],w[v[i]]);
		x[v[i]]=y[i];
		tp.add(v[i],x[v[i]],w[v[i]]);
	}
	for(int i=1;i<=cnt;i++)tp.query(tp.rt[i]);
	for(int i=1;i<=n;i++)cout<<res1[i]*(res2[i]-1)<<endl;
	return 0;
}

``````
