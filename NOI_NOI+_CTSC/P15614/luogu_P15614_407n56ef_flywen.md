$\text{upd 2026.10.8}$：之前的树套树做法假了。

$O(n\log n)$ 做法，最喜欢线段树了。

模拟赛题。

定义 $f_i$ 为从 $i$ 走到 $n$ 的最大幸福值。

$$\begin{aligned}f_i&=h_i+\max_{j=i+1}^{i+t_i}f_j-\lfloor\frac{j-i}{k}\rfloor d\\&=h_i+\max_{j=i+1}^{i+t_i}f_j-\lfloor\frac{j}{k}\rfloor d+\lfloor\frac{i}{k}\rfloor d+[j\bmod k<i\bmod k]d\\&=h_i+\lfloor\frac{i}{k}\rfloor d+\max_{j=i+1}^{i+t_i}f_j-\lfloor\frac{j}{k}\rfloor d+[j\bmod k<i\bmod k]d\end{aligned}
$$

设 $g_j=f_j-\lfloor\frac{j}{k}\rfloor d$，用线段树维护一下。

然而后面有一项 $[j\bmod k<i\bmod k]d$，系数为 $0$ 或 $1$，讨论一下 $j\bmod k$ 与 $i\bmod k$ 的关系，分两个余数区间查询就行。

需要维护序列和余数两维度上的区间信息，线段树套线段树即可，时间复杂度为 $O(n\log n\log k)=O(n\log^2n)$。

模拟赛时数据加强至 $n\leq5\times10^5$，但未能将我的空间卡飞。毕竟动态开点总会有点不用新建。

::::info[code]
```cpp
#define ll long long
#define inf 1000000000000000000

int cnt,rt[N<<2];
struct node{ int ls,rs;ll mx; }seg[N*400];

void modify(int &x,int l,int r,int p,ll v){
	if(!x)x=++cnt,seg[x].mx=-inf;
	if(l==r){seg[x].mx=max(seg[x].mx,v);return;}
	int mid=l+r>>1;
	if(p<=mid)modify(seg[x].ls,l,mid,p,v);
	else modify(seg[x].rs,mid+1,r,p,v);
	seg[x].mx=max(seg[seg[x].ls].mx,seg[seg[x].rs].mx);
}
void Modify(int x,int l,int r,int p,int q,ll v){
	modify(rt[x],0,k-1,q,v);
	if(l==r)return;
	int mid=l+r>>1;
	if(p<=mid)Modify(x<<1,l,mid,p,q,v);
	else Modify(x<<1|1,mid+1,r,p,q,v);
}
ll qry(int x,int l,int r,int ql,int qr){
	if(!x)return -inf;if(ql<=l&&r<=qr)return seg[x].mx;
	int mid=l+r>>1;
	if(qr<=mid)return qry(seg[x].ls,l,mid,ql,qr);
	if(ql>mid)return qry(seg[x].rs,mid+1,r,ql,qr);
	return max(qry(seg[x].ls,l,mid,ql,qr),qry(seg[x].rs,mid+1,r,ql,qr));
}
ll Qry(int x,int l,int r,int ql,int qr,int Ql,int Qr){
	if(Ql<=l&&r<=Qr)return qry(rt[x],0,k-1,ql,qr);
	int mid=l+r>>1;
	if(Qr<=mid)return Qry(x<<1,l,mid,ql,qr,Ql,Qr);
	if(Ql>mid)return Qry(x<<1|1,mid+1,r,ql,qr,Ql,Qr);
	return max(Qry(x<<1,l,mid,ql,qr,Ql,Qr),Qry(x<<1|1,mid+1,r,ql,qr,Ql,Qr));
}

int main(){
	n=in(),k=in(),d=in();
	for(int i=1;i<=n;++i)h[i]=in();
	for(int i=1;i<n;++i)t[i]=in();
	
	f[n]=h[n];seg[0].mx=-inf;
	Modify(1,1,n,n,n%k,f[n]-(n/k)*d);
	for(int i=n-1;i;--i){
		ll q=Qry(1,1,n,i%k,k-1,i+1,i+t[i]);
		if(i%k-1>=0)q=max(q,Qry(1,1,n,0,i%k-1,i+1,i+t[i])+d);
		f[i]=h[i]+(i/k)*d+q;
		Modify(1,1,n,i,i%k,f[i]-(i/k)*d);
	}
	printf("%lld",f[1]);
	
	return 0;
}
```
::::

观察一下我们在维护什么，其实是 $\lfloor\frac{n}{k}\rfloor$ 个大小为 $k$ 的块与一个大小 $n\bmod k$ 的残块。对于每次查询，我们要在区间中求位置余数 $j\bmod k$ 大于等于或小于 $i\bmod k$ 的 $g_j$ 最大值。

不妨将查询序列区间按块拆开。

对于散块，我们考察块内下标 $(j,j\bmod k)$ 的分布，发现是一条斜线，直接使用一棵序列线段树查询，时间复杂度 $O(n\log n)$。

考虑整块。因为位置余数值域大小只有 $k$，开 $k$ 棵大小为 $\lfloor\frac{n}{k}\rfloor$ 的线段树，第 $i+1$ 棵节点 $[l,r]$ 维护位置余数大于等于或小于 $i$，且位于 $[l,r]$ 块的 $g_j$ 最大值。查询显然只用在一棵树上完成，时间复杂度 $O(n\log n)$。

修改考虑算完整个块后一起完成，计算块内的后缀或前缀最大值，这显然就是块内余数大于等于或小于 $i$ 的 $g_j$ 最大值，对 $k$ 棵树分别进行单点修改即可。

综上，总时间复杂度 $O(n\log n)$。
