场切了，但是乱搞......不过乱搞好像是有正确性的？

## 测试点 1~2
暴力枚举 $x,y,z$，时间复杂度 $O(qn^3)$，期望得分 10 pts。
## 测试点 3~4
考虑枚举 $y$，显然条件转换为 $A_x+A_z\ge 2A_y$，那么我们肯定希望 $A_x,A_z$ 尽可能大，处理出来区间的前后缀 max，对每个询问可以做到 $O(n)$，时间复杂度 $O(nq)$，期望得分 25 pts。

## 测试点 6~20
显然你会说我们希望 $A_x,A_y,A_z$ 尽可能大，于是我们取出前 $K$ 大的 $A_i$，跑一遍暴力，但你会发现一个 hack，就是序列中有 2 个很大的数，其他数都很小，这个时候你可能会让这两个数分别是 $A_x,A_z$，然后在 $[x,z]$ 内不一定有前 $K$ 大的数，答案就不优了。

也就是说，你会希望找到一些数作为 $A_y$，其负责考虑上述情况的贡献。

你就会想到把 $K$ 个数中相邻两个数的区间 max 取出来，一共会有 $2K$ 个数，跑一遍暴力就对了。

取出前 $K$ 大可以使用线段树暴力维护，时间复杂度是 $O(qK\log n)$。你直觉上感觉 $K$ 是 $O(\log V)$ 级别的，取 $K=32$ 发现过不去大样例，取 $K=64$ 即可通过本题。

然后我的代码常数非常大，所以对于区间长度比较小的询问直接跑暴力，这样的话刚刚好卡过去。

代码写得很丑 qwq。
```
const int N=1e6+5;
const ll inf=1e17;
int n,q,T;
int a[N];
ll pre[N],suf[N];
ll b[N];
ll solve(int k){
	pre[0]=suf[k+1]=-inf;
	for(int i=1;i<=k;i++)
		pre[i]=max(pre[i-1],b[i]);
	for(int i=k;i>=0;i--)
		suf[i]=max(suf[i+1],b[i]);
	ll res=-inf;
	for(int i=2;i<k;i++)
		if(pre[i-1]+suf[i+1]>=2*b[i])
			chkmax(res,b[i]+pre[i-1]+suf[i+1]);
	return res;
}
struct Node{
	ll v,p;
	bool operator<(Node t){
		return p<t.p;
	}
}tr[N<<2];
ll lazy[N<<2];
inline Node operator+(Node a,Node b){
	Node c;
	c.v=max(a.v,b.v);
	if(a.v==c.v)c.p=a.p;
	else c.p=b.p;
	return c;
}
#define mid ((l+r)>>1)
#define lson u<<1,l,mid
#define rson u<<1|1,mid+1,r
void pushup(int u){
	tr[u]=tr[u<<1]+tr[u<<1|1];
}
void cover(int u,ll v){
	lazy[u]+=v;
	tr[u].v+=v;
}
void pushdown(int u){
	cover(u<<1,lazy[u]);
	cover(u<<1|1,lazy[u]);
	lazy[u]=0;
}
void modify(int u,int l,int r,int x,int y,ll v){
	if(x<=l&&r<=y)return cover(u,v);
	pushdown(u);
	if(x<=mid)modify(lson,x,y,v);
	if(y> mid)modify(rson,x,y,v);
	pushup(u);
}
Node query(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y)return tr[u];
	pushdown(u);
	if(x> mid)return query(rson,x,y);
	if(y<=mid)return query(lson,x,y);
	return query(lson,x,y)+query(rson,x,y);
}
void build(int u,int l,int r){
	if(l==r)return (void)(tr[u].v=a[l],tr[u].p=l);
	build(lson),build(rson);
	pushup(u);
}
#define root 1,1,n
vector<Node> seq,ext;
const int C1=64,C2=400;
int main(){
	n=read(),q=read();
	for(int i=1;i<=n;i++)a[i]=read();
    build(root);
	while(q--){
		int o=read(),l=read(),r=read();
		if(o==1){
			if(r-l+1<=C2){
				int i=0;
				for(int j=l;j<=r;j++)b[++i]=query(root,j,j).v;
				ll res=solve(i);
				if(res!=-inf)printf("%lld\n",res);
				else printf("No\n");
			}
			else{
				seq.clear(),ext.clear();
				int K=C1;
				while(K--){
					Node t=query(root,l,r);
					modify(root,t.p,t.p,-inf);
					seq.pb(t);
				}
				seq.pb((Node){0,r+1});
				sort(seq.begin(),seq.end());
				int L=l-1;
				for(auto v:seq){
					if(v.p!=L+1)ext.pb(query(root,L+1,v.p-1));
					L=v.p;
					if(v.p!=r+1)ext.pb(v);
				}
				int i=0;
				for(auto v:ext)b[++i]=v.v;
				ll res=solve(i);
				if(res!=-inf)printf("%lld\n",res);
				else printf("No\n");
				for(auto v:seq)if(v.p!=r+1)modify(root,v.p,v.p,inf);
			}
		}
		else modify(root,l,r,read());
	}
}
```
赛时发现大样例都过了就没管了，本来以为是错的，后面发现其实是对的。

那么为什么 $K=64$ 具有正确性呢？

首先我们证明取到最值的时候一定有 $A_x,A_z$ 为前 $K$ 大，$A_y$ 自然也会在我们取出的数里面。

显然如果 $A_y$ 最大，那么一定会有 $A_x=A_y=A_z$，命题成立。

否则由于 $A_x$ 是 $[l,y)$ 内的 max，$A_y$ 是 $(y,r]$ 内的 max，$A_x,A_z$ 至少有一个是全局 max，不妨假设 $A_x$ 是全局 max。

考虑取出 $(x,z)$ 内的 max $A_{y_1}$，则 $(x,y_1)$ 内的数均 $< A_z$ ，否则取 $z=y_1$ 会得到更优的答案。

我们再取出 $(y_1,z)$ 内的 max $A_{y_2}$，同理有 $(y_1,y_2)$ 内的数 $< A_z$，且我们会有 $A_{y_1}-A_x>A_{y_2}-A_{y_1}$，也即 $2A_{y_1}-A_x>A_{y_2}$。

我们按照上述方法套娃，在操作 $\log V$ 次后 $A_y$ 就掉出值域了，我们发现这样所有大于 $A_z$ 的数只有我们选出的 $A_y$，最多有 $\log V$ 个。

同理对于 $[l,x)$ 范围内比 $A_z$ 大的数可以同样证明只有 $\log V$ 个数大于 $A_z$。

对于 $(z,r]$ 范围内的数，显然也不会大于 $A_z$，于是我们选出的前 $K$ 大的数一定包含 $A_x,A_z$。命题得证。

于是取出这样 $2K$ 个数就一定包含最优的三元组，于是这个就由乱搞变成了正确的做法 23333。

然而这个做法因为跑得比较满，常数巨大，还是不敌 std。
