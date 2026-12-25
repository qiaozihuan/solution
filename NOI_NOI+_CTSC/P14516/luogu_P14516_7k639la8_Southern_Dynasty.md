形式和 CF2077E 几乎一样，但是 $=$ 变 $\ge$ 使得原限制弱化了很多，但又新增了 $a_i=0$ 的限制。发现没有 $a_i=0$ 时答案就是 $\max a_i$。否则将 $a_i=0$ 的位置删除，再将剩下所有奇偶性相同的段合并起来，这样每个段每次只能被染一个，所以答案是最大的段。

扫描线一手，对于 $r$，考虑 $l$ 是否和其同段。对于 $l,r$ 同段，答案就是 $l\sim r$ 的和，预处理出最小的 $l$ 之后就是区间加。否则，可以直接将答案和当前 $r$ 所在段的大小 chkmax。注意到答案关于 $l$ 有单调性，可以线段树二分维护。复杂度 $O(n\log n)$。

代码很好写，但是跑得很慢：

```cpp
int n,pre[N];
ull a[N],s[N];
struct Node{
	int l,r;
	ull mx,mn,sum,add,cov;
	inline void Add(ull w){mx+=w,mn+=w,sum+=(r-l+1)*w,add+=w;}
	inline void Cov(ull w){mx=mn=w,sum=(r-l+1)*w,add=0,cov=w;}
}node[N<<2];
inline int ls(int p){return p<<1;}
inline int rs(int p){return p<<1|1;}
inline void push_up(int p){
	node[p].mx=max(node[ls(p)].mx,node[rs(p)].mx);
	node[p].mn=min(node[ls(p)].mn,node[rs(p)].mn);
	node[p].sum=node[ls(p)].sum+node[rs(p)].sum;
}
void build(int p,int l,int r){
	node[p].l=l,node[p].r=r;
	if(l==r) return;
	int mid=l+((r-l)>>1);
	build(ls(p),l,mid);
	build(rs(p),mid+1,r);
}
inline void push_down(int p){
	if(node[p].add) node[ls(p)].Add(node[p].add),node[rs(p)].Add(node[p].add),node[p].add=0;
	if(node[p].cov) node[ls(p)].Cov(node[p].cov),node[rs(p)].Cov(node[p].cov),node[p].cov=0;
}
void upd(int p,int ql,int qr,ull w){
	int l=node[p].l,r=node[p].r;
	if(ql<=l&&r<=qr) return node[p].Add(w);
	push_down(p);
	int mid=l+((r-l)>>1);
	if(ql<=mid) upd(ls(p),ql,qr,w);
	if(qr>mid) upd(rs(p),ql,qr,w);
	push_up(p);
}
void cmax(int p,int ql,int qr,ull w){
	if(node[p].mn>=w) return;
	int l=node[p].l,r=node[p].r;
	if(ql<=l&&r<=qr&&node[p].mx<=w) return node[p].Cov(w);
	push_down(p);
	int mid=l+((r-l)>>1);
	if(ql<=mid) cmax(ls(p),ql,qr,w);
	if(qr>mid) cmax(rs(p),ql,qr,w);
	push_up(p);
}
signed main(){
	read(n);
	pre[0]=1;
	for(int i=1;i<=n;++i){
		read(a[i]);
		pre[i]=pre[i-1],s[i]=s[i-1]+a[i];
		if(a[i]&&i%2!=pre[i]%2) pre[i]=i;
	}	
	build(1,1,n);
	ull ans=0;
	for(int i=1;i<=n;++i){
		upd(1,pre[i],i,a[i]);
		cmax(1,1,pre[i],s[i]-s[pre[i]-1]);
		ans+=node[1].sum;
	}
	println(ans);
	return 0;
}
```
