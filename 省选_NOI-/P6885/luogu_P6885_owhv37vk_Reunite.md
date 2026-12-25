## 一
---
挺好的一道题，被搬到联考里了然后~~被切了一车~~。

先给出一个结论：**操作的过程相当于取出一个子序列，翻转之后塞到首元素左边**。

证明是简单的，由于首元素固定，对于后面的每个元素，如果选择放到序列左边，那一定是在首元素左边。后放的更靠左，即相对顺序变为倒序。

考虑如何解决第一问，取出子序列这个操作并不好做，但是注意到严格上升以及翻转这两个突破点，我们设 $f_{1,i},f_{2,i}$ 为**从后往前**，到了 $i$ 这个位置，最长上升及最长下降子序列的长度，则第一问答案为：

$$\large \max_{i=1}^{n} \{f_{1,i}+f_{2,i}-1 \}$$

其实这个式子的意义很显然，就是把最长下降子序列翻折过去，和最长上升子序列拼起来，减去共有的 $a_i$ 这个贡献。因为严格上升和严格下降一定无交，所以这个式子的必要性是成立的。

那么有没有可能漏掉最优解呢？其实是不会的，考虑在枚举 $i$ 的时候，如果 $[1,i-1]$ 有值可以拼出更优的 $f_{1,i}+f_{2,i}-1$，那么上式虽然在 $i$ 处无法取到最优解，但是在 $[1,i-1]$ 中比能拼出更优的 $j$ 一定能取到最优。

至此，第一问得到解决。

## 二
---
有了上面的思路，统计方案其实是简单的。我们同时记录 $g_{1,i},g_{2,i}$ 表示后缀最长上升、下降子序列的方案数。

因为最长上升、下降子序列的方案互不干涉，所以这部分的贡献是 $g_{1,i} \cdot g_{2,i}$。剩下有 $n-f_{1,i}-f_{2,i}+1$ 的数放左方右对答案都没有影响，这部分的贡献就是 $2^{n-f_{1,i}-f_{2,i}+1}$。

记第一问的答案为 $mx$，则第二问的答案为：

$$\large \sum_{i=1}^{n}g_{1,i} \cdot g_{2,i}\cdot2^{n-f_{1,i}-f_{2,i}+1} [f_{1,i}+f_{2,i}-1=mx] $$


用树状数组简单维护即可，时间复杂度 $O(n\log_2n)$。

## 三
---
```cpp

inline void add(int x,int k,int mx){
	while(x<=n){
		if(t[x]<mx) t[x]=mx,g[x]=k;
		else if(t[x]==mx) g[x]=(g[x]+k)%mod;
		x+=x&-x;
	}
	return ;
}

inline pair <int,int> ask(int x){
	int mx=0,s=0;
	while(x){
		if(t[x]>mx) mx=t[x],s=g[x];
		else if(t[x]==mx) s=(s+g[x])%mod;
		x^=x&-x;
	}
	return make_pair(mx,s);
}

int main(){
	in(n);
	for(int i=1;i<=n;i++) in(a[i]),b[i]=a[i];
	sort(b+1,b+1+n);
	m=unique(b+1,b+1+n)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+1+m,a[i])-b;
	for(int i=n;i>=1;i--){
		pair <int,int> tmp=ask(a[i]-1);
		f1[i]=tmp.first+1;
		g1[i]=tmp.second+(f1[i]==1?1:0);
		add(a[i],g1[i],f1[i]);
	}
	memset(t,0,sizeof(t));
	memset(g,0,sizeof(g));
	for(int i=n;i>=1;i--){
		pair <int,int> tmp=ask(n-a[i]);
		f2[i]=tmp.first+1;
		g2[i]=tmp.second+(f2[i]==1?1:0);
		add(n-a[i]+1,g2[i],f2[i]);
	}
	int mx=0;
	for(int i=1;i<=n;i++)
		mx=max(mx,f1[i]+f2[i]-1);
	printf("%d ",mx);
	ll ans=0,er=1;
	for(int i=1;i<=n-mx;i++) er=er*2%mod;
	for(int i=1;i<=n;i++)
		if(f1[i]+f2[i]-1==mx) ans=(ans+1ll*g1[i]*g2[i]%mod*er%mod)%mod;
	printf("%lld\n",ans);

	return 0;
}

```
