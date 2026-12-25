### Solution

将 $\texttt E$ 看为 $0$，$\texttt H$ 看为 $1$，则每道题目对应一个二进制数，则一个长为 $m$ 序列 $p$ 合法当且仅当 $\forall 1\le i<m$，$p_i\operatorname{ or }p_{i+1}=p_{i+1}$。

考虑 DP。但这个转移是基于值域的，直接做不太好做。我们考虑将 $p_i$ 相等的缩成一段，再对这个段进行扩充。显然，对于每一个 $p_i=x$ 的段，扩充的方案数是 $val_x=\sum_{i=1}^{cnt_x}{cnt_x}^{\underline i}$，其中 $cnt_x$ 是原序列中 $x$ 出现的次数。

设 $f_i$ 为以 $i$ 为结尾的方案数。不难得到转移式：

$$f_i=val_i\times(1+\sum_{\substack{j\operatorname{ or }i=i\\j\ne i}}f_j)$$

转移里面那一坨是 FWT 状物，类似分治 NTT，我们考虑把 DP 搬到分治上做。

设 ${\rm solve}(l,r)$ 计算 $\forall i\in[l,r)$，只考虑 $[l,r)$ 内贡献的 $f_i$。换句话说，${\rm solve}(l,r)$ 执行完毕时有：

$$f_i=val_i\times(1+\sum\limits_{\substack{j\operatorname{ or }i=i\\j\ne i\\j\in[l,r)}}f_j)$$

设 $mid=\dfrac{l+r}{2}$。我们先计算 $\text{solve}(l,mid)$，再考虑 $[l,mid)$ 对 $[mid,r)$ 的贡献，再计算 $\text{solve}(mid,r)$。

$[l,mid)$ 对 $[mid,r)$ 的贡献显然可以 FWT 搞，于是这题可以在 $O(nm+m^22^m)$ 的时间内解决。

如果希望得到 $O(nm+m2^m)$ 的做法，只需要在分治过程中动态维护 FWT 数组即可。

闲话：所以分治 NTT 精细实现可以做到 $O(n\log n)$？有点牛逼。

### Code

给一下核心代码。

$O(nm+m^22^m)$ 的实现：

```cpp
ll f[N],g[N];
void fwt(ll *f,int n){
	for(int i=1;i<n;i<<=1)
		for(int j=0;j<n;j+=i<<1)
			for(int k=0;k<i;k++)
				f[i|j|k]=(f[i|j|k]+f[j|k])%mod;
}
void solve(int l,int r){
	if(r-l==1){
		f[l]=(f[l]+1)*val[l]%mod;
		return;
	}
	int mid=(l+r)>>1;
	solve(l,mid);
	copy(g,f+l,mid-l);
	fwt(g,mid-l);
	for(int i=mid;i<r;i++)
		f[i]=(f[i]+g[i-mid])%mod;
	solve(mid,r);
}
```

$O(nm+m2^m)$ 的实现：

```cpp
ll f[N],g[N];
void solve(int l,int r){
	if(r-l==1){
		f[l]=(f[l]+1)*val[l]%mod;
		g[l]=f[l];
		return;
	}
	int mid=(l+r)>>1;
	solve(l,mid);
	for(int i=mid;i<r;i++)f[i]=(f[i]+g[i-mid+l])%mod;
	solve(mid,r);
	for(int i=mid;i<r;i++)g[i]=(g[i]+g[i-mid+l])%mod;
}
```
