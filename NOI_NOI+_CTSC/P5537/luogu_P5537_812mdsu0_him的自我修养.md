## 题意
~~简洁明了，不解释了。~~

## 解法：
这题看着没有任何思路，~~除了暴力~~。打开我们的题目标签，映入眼帘了一个标签：哈希！

~~想不到，根本想不到~~。

再看一眼题面，发现并没有修改数的操作，所以对于每一个节点，从树根到节点的路径是固定的，所以可以猜测是对于从树根到节点的路径做哈希。

由于哈希具有可加可减性，所以我们可以拼出一段的哈希值，自然想到用线段树维护。

那么怎么判断呢？首先考虑查询从根节点出发，树并不会改变，直接预处理出所有哈希值，然后二分答案。在 $x \neq 1$ 时，由于哈希具有可加减性，所以就是判断 $hash_v=hash_x+hash_{l_{\dots}r}$。如果相等，就往后找，否则往前找。

预处理所有的哈希值并存表，用线段树维护。然后对于每次查询，在线段树上二分长度，并判段能否走到。复杂度是 $O(n \log^2n)$ 的。

## code
```
#include <bits/stdc++.h>
using namespace std;
int n,m,Q,rt;
const int N=1e6+5;
vector<int> g[N];
pair<int,int> po[N],h[N];
const pair<int,int> seed=make_pair(71,853);
const pair<long long,long long> mod=make_pair(1e9+7,1e9+9);
int read(){
	int s=0;char ch=getchar();
	while(!isdigit(ch)) ch=getchar();
	while(isdigit(ch)) s=(s<<3)+(s<<1)+ch-'0',ch=getchar();
	return s;
}
pair<int,int> operator +(const pair<int,int> &x,const pair<int,int> &y){
	return make_pair((x.first+y.first)%mod.first,(x.second+y.second)%mod.second);
}
pair<int,int> operator *(const pair<int,int> &x,const pair<int,int> &y){
	return make_pair((int)(((long long)x.first*(long long)y.first)%mod.first),(int)(((long long)x.second*(long long)y.second)%mod.second));
}
bool operator ==(const pair<int,int> &x,const pair<int,int> &y){
    return (x.first==y.first && x.second==y.second);
}
void init(){
	po[0]=make_pair(1,1);
	for(int i=1;i<=n;i++) po[i]=po[i-1]*seed;
}
void dfs(int u){
	sort(g[u].begin(),g[u].end());
	int cnt=0;
	for(int sz=g[u].size(),i=0;i<sz;i++){
		int v=g[u][i];
		++cnt;
		h[v]=h[u]*seed+make_pair(cnt,cnt);
		dfs(v);
	}
}
struct edge{
	pair<int,int> to;
	int w,nxt;
} e[N];
const int se=24601,p=1e6-17;
int head[N],cnt;
struct hashtable{
	void add(const int a,const pair<int,int> b,const int c){
		cnt++;
		e[cnt].to=b;
		e[cnt].w=c;
		e[cnt].nxt=head[a];
		head[a]=cnt;
	}
	void insert(const pair<int,int> a,const int b){
		int tmp=(a.first*se+a.second)%p;
		add(tmp,a,b);
	}
	int query(pair<int,int> a){
		int tmp=(a.first*se+a.second)%p;
		for(int i=head[tmp];i;i=e[i].nxt){
			if(e[i].to==a) return e[i].w;
		}
		return -1;
	}
} ha;
struct tree{
	int l,r;
	pair<int,int> val;
} t[N<<2];
void pushup(int root,int len){
	t[root].val=t[root<<1].val*po[len]+t[root<<1|1].val;
}
void build(int root,int l,int r){
	t[root].l=l,t[root].r=r;
	if(l==r){
		int xx=read();
		t[root].val=make_pair(xx,xx);
		return ;
	}
	int mid=(l+r)>>1;
	build(root<<1,l,mid),build(root<<1|1,mid+1,r);
	pushup(root,t[root].r-mid);
}
void upd(int root,int pos,int x){
	if(t[root].l==t[root].r){
		t[root].val=make_pair(x,x);
		return ;
	}
	int mid=(t[root].l+t[root].r)>>1;
	if(pos<=mid) upd(root<<1,pos,x);
	else upd(root<<1|1,pos,x);
	pushup(root,t[root].r-mid);
}
pair<int,int> query(int root,int l,int r){
	if(l<=t[root].l && t[root].r<=r) return t[root].val;
	int mid=(t[root].l+t[root].r)>>1;
	if(r<=mid) return query(root<<1,l,r);
	else if(l>mid) return query(root<<1|1,l,r);
	else return query(root<<1,l,r)*po[min(r,t[root].r)-mid]+query(root<<1|1,l,r);
}
int query1(int root,int l,int r,pair<int,int> x){
	if(t[root].l==t[root].r) return ha.query(x*seed+t[root].val);
	int mid=(t[root].l+t[root].r)>>1;
	if(r<=mid) return query1(root<<1,l,r,x);
	else if(l>mid) return query1(root<<1|1,l,r,x);
	else{
		pair<int,int> hh=x*po[mid-max(t[root].l,l)+1]+(l<=t[root].l?t[root<<1].val:query(root,l,mid));
		int w=ha.query(hh);
		if(w==-1) return query1(root<<1,l,r,x);
		else{
			int tmp=query1(root<<1|1,l,r,hh);
			return tmp==-1?w:tmp;
		}
	}
}
signed main(){
	n=read(),m=read(),Q=read();
	init();
	for(int i=1;i<=n;i++){
		int x=read();
		if(!x) rt=i;
		else g[x].push_back(i);
	}
	h[rt]=make_pair(0,0);
	dfs(rt);
	for(int i=1;i<=n;i++) ha.insert(h[i],i);
	build(1,1,m);
	while(Q--){
		int op=read(),x,l,r,ans;
		if(op==1){
			x=read(),l=read(),r=read();
			ans=query1(1,l,r,h[x]);
			printf("%d\n",ans==-1?x:ans);
		}else{
			l=read(),x=read();
			upd(1,l,x);
		}
	}
	return 0;
}
```
ps：这题有个坑点，就是由于要用哈希，所以会有如下代码：
```
pair<int,int> operator *(const pair<int,int> &x,const pair<int,int> &y){
	return make_pair((int)(((long long)x.first*(long long)y.first)%mod.first),(int)(((long long)x.second*(long long)y.second)%mod.second));
}
```
很显然 $10^5 \times 10^5$ 会爆 ```int```，所以就到 ```#define int long long```但是内存会炸，所以全局 ```int```，在计算 ```pair*pair``` 时特殊开 ```long long```，最后转回```int```让结果自然溢出就可以啦。
