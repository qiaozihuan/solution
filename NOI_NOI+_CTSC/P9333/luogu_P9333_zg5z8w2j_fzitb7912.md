题解摘自[做题记录](https://www.luogu.com.cn/article/3frkfgyz)。

## 分析

对于第 $i$ 个人当总统的情况，可以发现当去掉第 $i$ 个人的所有投票后，因为赞成的票数不会增加，所以当第 $j$ 项投票的赞成票数量小于 $\lfloor \frac{n}{2}\rfloor$ 时，是不可能有贡献的。而当数量大于 $\lfloor \frac{n}{2}\rfloor$ 时，在最坏情况下也不会小于 $\lfloor \frac{n}{2}\rfloor$，所以是一定有贡献的。

那么现在只需要考虑等于 $\lfloor \frac{n}{2}\rfloor$ 的情况。记其下标集合为 $s$。现在考虑对于一个人 $j$，那么他的贡献将是：$-\sum\limits_{x\in s}^{} [a_{j,x}=1]$。可以将 $s$ 看作一个二进制数，其中 $x \in s$ 的位置为 $1$，记为 $t$，那么贡献就是 $-|t  \cup a_j|$。所以现在对于第 $i$ 个人当总统的情况，我们就只需要解决除了 $i$ 以外 $|t \cup a_j|$ 的最小值。$j \ne i$ 这个限制很弱，统计最小和次小就行了。

现在问题就变成求 $|x \cup a_i|$ 的最小值。因为 $a_i$ 是 $x \cup a_i$ 的超集，$x\cup a_i$ 是 $x$ 的子集。所以我们可以考虑先处理前半部分再处理后半部分。但是如果取 $\min$ 的话就会出现 $x$ 的答案变成 $0$ 的情况。因为空集是 $a_i$ 的子集同时也一定是 $x$ 的子集。如果我们将 $a_i$ 取反，求 $|x \cup b_i|$ 的最大值，再拿 $|x|$ 减去，就可以用两遍 SOS DP 解决了。时间复杂度 $O(m2^m)$。

这里只针对了最大值，实际上为了保证 $i \ne j$ 还需要记录次大值。证明可行简单。参考 CSP-J 2024 T4 题解。

注意记录最大值和次大值的时候，需要保证这两个值的编号不同。

## 代码

```cpp
il pii get1(pii x,pii y){
	vector<int> v;v.clear();
	v.push_back(x.x),v.push_back(x.y),v.push_back(y.x),v.push_back(y.y);
	sort(v.begin(),v.end(),[](int x,int y){
		return __builtin_popcount(b[x])>__builtin_popcount(b[y]);
	});
	unique(v.begin(),v.end())-v.begin();
	return {v[0],((int)v.size())==1?0:v[1]};
}
il pii get2(pii x,pii y,int s_){
	vector<int> v;v.clear();
	v.push_back(x.x),v.push_back(x.y),v.push_back(y.x),v.push_back(y.y);
	sort(v.begin(),v.end(),[s_](int x,int y){
		return __builtin_popcount(b[x]&s_)>__builtin_popcount(b[y]&s_);
	});
	unique(v.begin(),v.end())-v.begin();
	return {v[0],((int)v.size())==1?0:v[1]};
}

il void solve(){
	n=rd,m=rd,T=(1ll<<m)-1;
	for(re int i=1;i<=n;++i){
		b[i]=T;
		for(re int j=1;j<=m;++j){
			int x=rd;
			a[i][j]=x,cnt[j]+=x;
			if(x==1) b[i]^=(1ll<<(j-1));
		}
		f[b[i]]=get1(f[b[i]],{0,i});
	}
	for(re int i=0;i<m;++i)
	for(re int j=0;j<(1ll<<m);++j)
	if(!((j>>i)&1)) f[j]=get1(f[j],f[j^(1ll<<i)]);
	for(re int i=0;i<m;++i)
	for(re int j=0;j<(1ll<<m);++j)
	if((j>>i)&1) f[j]=get2(f[j],f[j^(1ll<<i)],j);
	for(re int i=1;i<=n;++i){
		int x=0,sum=0;
		for(re int j=1;j<=m;++j){
			int Cnt=cnt[j]-a[i][j];
			if(Cnt>(n/2)) ++sum;
			else if(Cnt==(n/2)) ++sum,x|=(1ll<<(j-1));
		}
		sum-=__builtin_popcount(x);
		pii s=f[x];
		int Max=0;
		if(s.x!=i) Max=max(Max,1ll*__builtin_popcount(x&b[s.x]));
		if(s.y!=i) Max=max(Max,1ll*__builtin_popcount(x&b[s.y]));
		sum+=Max;
		printf("%lld\n",sum);
	}
    return ;
}
```
