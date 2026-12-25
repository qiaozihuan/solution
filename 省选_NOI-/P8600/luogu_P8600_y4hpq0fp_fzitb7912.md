题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/3yyu431w)。

## 分析

首先这道题可以转化成求有多少个区间 $[l,r]$，使得 $r-l=\max(a_l,a_{l+1},\dots,a_r)-\min(a_l,a_{l+1},\dots,a_r)$。然后这种问区间数量，且存在区间最大、最小值的题。有一种套路，详见 [AT_abc248_h](https://www.luogu.com.cn/article/mrksztx2) 的题解。第一次遇到这种套路是在做 Norma 的时候。感觉很强啊。

考虑分治。我们枚举左端点 $l$，那么现在已知 $\max(a_l,a_{l+1},\dots,a_{mid})=mx,\min(a_l,a_{l+1},\dots,a_{mid})=mi$。令 $Max_i=\max\limits_{j=mid+1}^{i}a_j,Min_i=\min\limits_{j=mid+1}^{i} a_j$。我们能够通过指针找到最远的一个 $j$，使得 $Max_j \le mx$。也能找到一个最远的 $k$，使得 $Min_k \ge mi$。现在进行分类讨论：

1. $r \le \min(j,k)$。此时区间最小、最大值固定。那么有：$r=mx-mi+l \land mid+1 \le r \le \min(j,k)$。
2. $\min(j,k) < r \le \max(j,k)$。这时有两种情况，以 $j <k$ 为例。此时区间最小值固定，区间最大值与 $Max_r$ 相等。那么有：$l-mi=r-Max_r\land \min(j,k) < r \le \max(j,k)$。
3. $\max(j,k)<r \le R$。此时区间最小值与 $Min_r$ 相等，区间最大值与 $Max_r$ 相等。那么有：$l=r+Min_r-Max_r \land \max(j,k) < r \le R$。

上面的所有满足条件的 $r$ 都可以分别用桶存起来，所以访问是能够做到 $O(1)$ 的。故时间复杂度为 $O(n\log n)$。

## 代码

```cpp
il void work(int l,int r){
	if(l==r) return ++ans,void(0);
	int mid=l+r>>1;
	work(l,mid),work(mid+1,r);
	Max[mid]=-inf,Min[mid]=+inf;
	for(re int i=mid+1;i<=r;++i){
		Max[i]=max(Max[i-1],a[i]);
		Min[i]=min(Min[i-1],a[i]);
		++vis3[i+Min[i]-Max[i]+n];
	}
	int mx=-inf,mi=inf;
	int i=mid,j=mid,k=mid,w=mid+1,s=mid+1;
	for(;i>=l;--i){
		mx=max(mx,a[i]),
		mi=min(mi,a[i]);
		while(j+1<=r&&Max[j+1]<=mx) ++j;
		while(k+1<=r&&Min[k+1]>=mi) ++k;
		while(w<=min(j,k)){
			--vis1[w-Max[w]+n];
			--vis2[w+Min[w]+n];
			++w;
		}
		while(s<=max(j,k)){
			if(s>=w){
				++vis1[s-Max[s]+n];
				++vis2[s+Min[s]+n];
			}
			--vis3[s+Min[s]-Max[s]+n];
			++s;
		}
		int R=mx-mi+i;
		if(mid<R&&R<=min(j,k)) ++ans;//1
		if(j<k) ans+=vis1[i-mi+n];
		if(k<j) ans+=vis2[i+mx+n];//2
		ans+=vis3[i+n];//3
	}
	while(w<=r){
		vis1[w-Max[w]+n]=0;
		vis2[w+Min[w]+n]=0;
		++w;
	}
	while(s<=r){
		vis3[s+Min[s]-Max[s]+n]=0;
		++s;
	}	
	return ;
}
```
