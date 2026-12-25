题解摘自[做题记录](https://www.luogu.com.cn/article/u60fmw50)。

## 分析

考虑扫描线。对于 $r$ 移动到 $r+1$，记 $pre_i$ 为最大的 $j(j<i)$，使得 $a_j=a_i$。那么对于 $[pre_r+1,r]$ 的所有 $l$，其区间出现过的数的个数都会较 $[l,r-1]$ 多 $1$。因为这题只考虑奇偶性，所以可以看作其奇偶性异或了 $1$。那么答案就是奇偶性为 $1$ 的子区间的数量。

像这种题，我们可以将子区间 $[l,r']$ 看作区间 $[l,r]$ 的前缀。只要我们扫描 $r$，我们就能在每个 $l$ 上面维护所有 $r\ge l$ 的前缀的答案了。记 $f_l$ 为 $l$ 的答案。则 $[l,r]$ 的所有子区间的答案就是 $\sum\limits_{l'=l}^{r} f_{l'}$。

那么这题就很简单了吧。不难发现，只有 $[pre_r+1,r]$ 的前缀较 $r-1$ 异或了 $1$，其余的相当于是复制一遍。因为要查询的是所有历史的前缀的和，我们记为 $sum$。又记 $cnt_0$ 为前缀为 $0$ 的数量，$cnt_1$ 同理。那么 $[pre_r+1,r]$ 的 $cnt_0$ 与 $cnt_1$ 将会交换。然后 $sum$ 增加量就为 $[1,r]$ 的 $cnt_1$。

这里有个 trick，就是像这种维护区间历史和的问题，通常可以用矩阵运算。形式化的，我们有：

对于异或操作：$\begin{bmatrix}cnt_0 &cnt_1&sum\end{bmatrix} \times \begin{bmatrix}0 & 1 & 0 \\ 1 & 0 & 0\\0 & 0 & 1\end{bmatrix}$。

对于更新历史和操作：$\begin{bmatrix}cnt_0 &cnt_1&sum\end{bmatrix} \times \begin{bmatrix}1 & 0 & 0 \\ 0 & 1 & 1\\0 & 0 & 1\end{bmatrix}$。

使用线段树与矩阵可以做到 $O(a^3n \log n)$ 的复杂度。

然后你会发现这题矩阵乘法过不了（如果不会卡常）。考虑正常懒标记。记 $tag1$ 表示区间翻转懒标记，$tag2$ 表示区间更新历史和的懒标记。实际上就是 CF997E 的做法，直接写上去就行了。时间复杂度 $O(n\log n)$。

注意懒标记下传的先后顺序，不然调很久。

## 代码

```cpp
il void up(int u){
	tr[u].cnt0=tr[ls(u)].cnt0+tr[rs(u)].cnt0;
	tr[u].cnt1=tr[ls(u)].cnt1+tr[rs(u)].cnt1;	
	tr[u].sum=tr[ls(u)].sum+tr[rs(u)].sum;
	return ;
}
il void down(int u){
	if(tr[u].tag1){
		swap(tr[ls(u)].cnt0,tr[ls(u)].cnt1);
		swap(tr[ls(u)].tag20,tr[ls(u)].tag21);
		swap(tr[rs(u)].cnt0,tr[rs(u)].cnt1);
		swap(tr[rs(u)].tag20,tr[rs(u)].tag21);
		tr[ls(u)].tag1^=1,tr[rs(u)].tag1^=1;
		tr[u].tag1=0;
	}	
	tr[ls(u)].sum+=tr[u].tag21*tr[ls(u)].cnt1+tr[u].tag20*tr[ls(u)].cnt0;
	tr[rs(u)].sum+=tr[u].tag21*tr[rs(u)].cnt1+tr[u].tag20*tr[rs(u)].cnt0;
	tr[ls(u)].tag21+=tr[u].tag21;
	tr[rs(u)].tag21+=tr[u].tag21;
	tr[ls(u)].tag20+=tr[u].tag20;
	tr[rs(u)].tag20+=tr[u].tag20;	
	tr[u].tag21=tr[u].tag20=0;	
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r) return tr[u].cnt0=1,void(0);
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	up(u);
	return ;
}
il void modify1(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r){
		swap(tr[u].cnt0,tr[u].cnt1);
		swap(tr[u].tag20,tr[u].tag21);
		tr[u].tag1^=1;
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify1(ls(u),l,r);
	if(mid< r) modify1(rs(u),l,r);
	up(u);
	return ;
}
il void modify2(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r){
		tr[u].sum+=tr[u].cnt1;
		tr[u].tag21+=1;
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify2(ls(u),l,r);
	if(mid< r) modify2(rs(u),l,r);
	up(u);
	return ;
}
il int query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].sum;
	int mid=tr[u].l+tr[u].r>>1,sum=0;
	down(u);
	if(l<=mid) sum+=query(ls(u),l,r);
	if(mid< r) sum+=query(rs(u),l,r);
	up(u);
	return sum;
}

il void solve(){
	n=rd;
	for(re int i=1;i<=n;++i) a[i]=rd;
	m=rd;
	for(re int i=1;i<=m;++i){
		int l=rd,r=rd;
		v[r].push_back({l,i});
	}
	build(1,1,n);
	for(re int i=1;i<=n;++i){
		pre[i]=lst[a[i]],lst[a[i]]=i;
		modify1(1,pre[i]+1,i);
		modify2(1,1,i);
		for(auto x:v[i]) ans[x.y]=query(1,x.x,i);
	}
	for(re int i=1;i<=m;++i) printf("%lld\n",ans[i]);
    return ;
}
```
