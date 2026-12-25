我们就是要在一个多项式上求一个等比数列对应的函数值。

直接大力推导，注意到

$$\begin{aligned}C_{i+j}^2-C_i^2-C_j^2&=\frac{(i+j)(i+j-1)-i(i-1)-j(j-1)}{2}\\&=\frac{(i+j)^2-(i+j)-i^2+i-j^2+j}{2}\\&=\frac{(i+j)^2-i^2-j^2}{2}\\&=ij\end{aligned}$$

得到

$$\begin{aligned}P(c^i)&=\sum\limits_{j=0}\limits^{n-1}a_jc^{ij}\\&=\sum\limits_{j=0}\limits^{n-1}a_jc^{C_{i+j}^2-C_i^2-C_j^2}\\&=c^{-C_i^2}\sum\limits_{j=0}\limits^{n-1}a_jc^{-C_j^2}c^{C_{i+j}^2}\end{aligned}$$

这种形式可以卷积。令 $b_j=a_{-j}c^{-C_{-j}^2},d_j=c^{C_{j}^2}$。

那么 $P(c^i)=c^{C_i^2}\sum\limits_{j=0}^{n-1}b_{-j}d_{i+j}$。

但是这个 $b_{-j}$ 有点难搞。改成令 $b_j=a_{n-1-j}c^{-C_{n-1-j}^2},d_j=c^{C_{j}^2}$。

那么 $P(c^i)=c^{-C_i^2}\sum\limits_{j=0}^{n-1}b_{n-1-j}d_{i+j}$。

这样差不多可以了。我们发现，最多需要下标为 $n+m-2$
的 $d$，$n-1$ 的 $b$，所以我们可以用长为 $n$ 的 $b$ 和长为 $n+m-1$ 的 $d$ 卷积，也只需要这么多了。

最后的答案，我们将 $b$ 和 $d$ 卷好后，得到多项式 $p$，那么 $\forall i\in\{0,1,…,m-1\},P(c^i)=c^{-C_i^2}p_{n-1+i}$。我们在求解的时候，遇到次幂为负数的式子，可以先针对它的绝对值快速幂，然后再求逆元。

时间复杂度 $O((n+m)(\log mod+\log (n+m)))$，空间复杂度 $O(n+m)$，可以通过此题。注意数组要开到大于等于 $2n+m-1$ 的最小的 $2$ 的次幂，这里是 $2^{22}=4194304$。

```cpp
inline void CZT(){
	cin>>n>>c>>m;
	for(ll i=0;i<n;i++)cin>>a[i];
	for(ll i=0;i<n;i++)b[i]=a[n-1-i]*ksm(ksm(c,(n-1-i)*(n-2-i)/2),mod-2)%mod;
	for(ll i=0;i<n+m-1;i++)d[i]=ksm(c,i*(i-1)/2);
	for(l=1,Q=-1;l<=n+n+m-1;l<<=1,Q++);
	for(ll i=0;i<l;i++)re[i]=(re[i>>1]>>1)|((i&1)<<Q);
	NTT(b,l,1);NTT(d,l,1);
	for(ll i=0;i<l;i++)b[i]=b[i]*d[i]%mod;
	NTT(b,l,-1);
	for(ll i=0;i<m;i++)cout<<ksm(ksm(c,i*(i-1)/2),mod-2)*b[n-1+i]%mod<<' ';
}
```

可以优化一下这个算法。注意到我们对于 $c$ 的次幂计算得特别频繁，所以可以用 $O(\sqrt{mod})$ 预处理 $O(1)$ 查询，达到 $O(\sqrt{mod}+(n+m)\log(n+m))$ 的时间复杂度。这里就不放代码了。

有疑问或者建议可以评论或者私信。
