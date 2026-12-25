比较套路的一个思路。

首先考虑你其实是一个并查集状物，但是有很多连边，你不能一个一个处理，但是你其实合并次数只有 $O(n)$ 次，所以你的问题就是你怎么找到可以合并的位置。

你记第 $i$ 个点所在集合的代表元素为 $fa_i$，首先你发现一次操作其实连接了 $(i,j),(i+1,j+1),......(i+k,j+k)$ 这样的点，要找到第一个可以合并的位置，其实相当于找到最小的 $fa_{i+w}\not = fa_{j+w}$，我们使用线段树维护哈希，二分找到第一个哈希值不一样的位置，然后合并即可。

合并的时候需要更新 $fa$，于是你想到把元素存到 vector 里面然后启发式合并即可。

时间复杂度 $O(n\log^2 n+m\log^2 n)$。
```
const int N=5e5+5,inf=1e9+7; const ull P=1145141;
int n,m,T;
set<int> st[N];
int fa[N];
ull pw[N];
struct Info{
	int len;
	ull hh;
}tr[N<<2];
#define mid ((l+r)>>1)
#define lson u<<1,l,mid
#define rson u<<1|1,mid+1,r
#define root 1,1,n
Info operator+(Info x,Info y){
	Info z; z.len=x.len+y.len;
	z.hh=x.hh*pw[y.len]+y.hh;
	return z;
}
void pushup(int u){tr[u]=tr[u<<1]+tr[u<<1|1];}
void build(int u,int l,int r){
	if(l==r)return (void)(tr[u].len=1,tr[u].hh=l);
	build(lson),build(rson);
	pushup(u);
}
void modify(int u,int l,int r,int p,int v){
	if(l==r)return (void)(tr[u].hh=v);
	if(p<=mid)
		modify(lson,p,v);
	else
		modify(rson,p,v);
	pushup(u);
}
Info query(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y)return tr[u];
	if(x> mid)return query(rson,x,y);
	if(y<=mid)return query(lson,x,y);
	return query(lson,x,y)+query(rson,x,y);
}
inline ull hsh(int l,int r){return query(root,l,r).hh; }
void merge(int x,int y){
	x=fa[x],y=fa[y];
	if(st[x].size()>st[y].size())swap(x,y);
	for(int v:st[x])modify(root,v,fa[v]=y),st[y].insert(v);
}
#undef mid
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)fa[i]=i,st[i].insert(i);
	pw[0]=1; for(int i=1;i<=n;i++)pw[i]=pw[i-1]*P;
	build(root);
	while(m--){
		int a=read(),b=read(),l=read()-1;
		int nw=0;
		while(nw<=l){ 
			if(hsh(a+nw,a+l)==hsh(b+nw,b+l))break;
			int L=nw,R=l;
			if(fa[a+nw]!=fa[b+nw])L=R=nw-1;
			while(L<R){
				int mid=(L+R+1)>>1; 
				if(hsh(a+nw,a+mid)==hsh(b+nw,b+mid))L=mid;
				else R=mid-1; 
			}
			nw=L+1; merge(a+nw,b+nw); nw++;
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++)if(fa[i]==i)ans++;
	printf("%d\n",ans); 
	return 0;
}
//  Think twice,code once
```
