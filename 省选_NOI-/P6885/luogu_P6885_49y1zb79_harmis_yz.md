题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/9zpicw3e)。

## 分析

考虑 DP。

不难发现，原题的操作相当于将序列剖成两个子序列，将其中一个翻转后将第二个拼在它后面。考虑枚举第一个在 $1$ 右边，且在最终的 LIS 上面的点 $i$。不难发现，$i$ 往后相当于是 $i$ 开头的一个最长上升子序列，$i$ 往前相当于是 $i$ 开头的一个最长下降子序列。直观的感受到，这两个子序列的交只有 $i$ 这个点。所以最终的最长上升子序列仅存在于 $i$ 开头的最长上升子序列与最长下降子序列拼起来的子序列中。

那么久很容易了。令 $f_i$ 表示 $i$ 往后的最长上升子序列长度，$fcnt_i$ 表示 $i$ 往后最长上升子序列数量；$g_i$ 和 $gcnt_i$ 同理。那么就有：$M=\max\limits_{i=1}^{n} (f_i+g_i-1)$。

现在考虑如何求方案数。对于一个 $i$，它存在于最终的最长上升子序列中当且仅当 $f_i+g_i-1=M$。那么此时这 $M$ 个数选出来的方案数即为 $fcnt_i \times gcnt_i$。然后剩下的点放左边、右边随便选，$1$ 这个点可以看作放在了空点的左边或者右边，所以总的方案数为：$\sum\limits_{i=1}^{n}fcnt_i\times gcnt_i\times 2^{n-M}[f_i+g_i-1=M]$。时间复杂度为 $O(n\log n)$。

## 代码

```cpp
il void add1(int x,int y,int z){
	while(x>=1){
		if(tr1[x]<=y){
			if(tr1[x]==y) tr2[x]=(tr2[x]+z)%p;
			else tr1[x]=y,tr2[x]=z;
		}
		x-=x&(-x);
	}
	return ;
}
il void add2(int x,int y,int z){
	while(x<=len){
		if(tr3[x]<=y){
			if(tr3[x]==y) tr4[x]=(tr4[x]+z)%p;
			else tr3[x]=y,tr4[x]=z;
		}
		x+=x&(-x);
	}
	return ;
}
il pii query1(int x){
	pii ans={0,0};
	while(x<=len){
		if(ans.x<tr1[x]) ans.x=tr1[x],ans.y=tr2[x];
		else if(ans.x==tr1[x]) ans.y=(ans.y+tr2[x])%p;
		x+=x&(-x);
	}
	return ans;
}
il pii query2(int x){
	pii ans={0,0};
	while(x>=1){
		if(ans.x<tr3[x]) ans.x=tr3[x],ans.y=tr4[x];
		else if(ans.x==tr3[x]) ans.y=(ans.y+tr4[x])%p;
		x-=x&(-x);
	}
	return ans;
}

il void solve(){
	n=rd;int M=0,ans=0;
	for(re int i=1;i<=n;++i) a[i]=rd,b[++len]=a[i];
	sort(b+1,b+len+1),len=unique(b+1,b+len+1)-(b+1);
	for(re int i=1;i<=n;++i) a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	for(re int i=n;i>=1;--i){
		pii x=query1(a[i]+1);
		f[i]=x.x+1;
		cnt_f[i]=x.y+(f[i]==1);
		pii y=query2(a[i]-1);
		g[i]=y.x+1;
		cnt_g[i]=y.y+(g[i]==1);
		add1(a[i],f[i],cnt_f[i]);
		add2(a[i],g[i],cnt_g[i]);	
		M=max(M,f[i]+g[i]-1);	
		cnt_f[i]%=p,cnt_g[i]%=p;
	}
	for(re int i=1;i<=n;++i)
	if(f[i]+g[i]-1==M){
		ans=(ans+cnt_f[i]*cnt_g[i]%p)%p;
	}
	printf("%lld %lld\n",M,ans*qmi(2,n-M,p)%p);
	return ;
}
```
