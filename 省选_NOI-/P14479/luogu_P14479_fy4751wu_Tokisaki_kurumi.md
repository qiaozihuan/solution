# [P14479](https://www.luogu.com.cn/problem/P14479)

思路：来一篇 $O(nq)$ 的题解。首先我们可以发现一个很简单的 dp，设 $f_i$ 表示到第 $i$ 位的最大价值，不难列出转移式子 $f_i=\max_{j=1}^{\frac{i}{2}}f_j+val_j$，$val_j$ 表示 $j$ 到 $i$ 的价值，不难发现 $val_j$ 与 $i$ 无关，因此可以与处理出来，前面相当于一段前缀 $\min$，时间复杂度 $O(n^2q)$，加上一些优化，你会发现直接通过了。接下来考虑正解，通过观察特殊性质可以感觉到正解一定与颜色有关，所以我们把相同颜色存到一个数组里。对于两个相同的颜色，我们可以通过他的下标来求出有贡献的分界点，这个分界点就是 $i-j$，于是我们每次找到这个最大的分界点，因为很显然长度越长一定越优。每次长度至少减半，时间复杂度 $\mathcal{O}(nq)$。

code

```cpp
int n,q;
int a[N],b[N];
int cnt;
vector<int> st[N];
int work(int x){
	if(x==1) return 0;
	int mid=x>>1;
	int pos=0;
	for(int i=1;i<=x;++i) st[b[i]].pb(i);
	for(int i=x;i>=1;--i){
		while(st[b[i]].back()-i>mid) st[b[i]].pop_back();
		if(st[b[i]].back()>=i*2) pos=max(pos,st[b[i]].back()-i);
	}
	for(int i=1;i<=x;++i) st[b[i]].clear();
	if(!pos) return 0;
	return work(pos)+1;
}
inline void solve(){
	read(n,q);
	for(int i=1;i<=n;++i){
		read(a[i]);
	}
	for(int i=1;i<=q;++i){
		int l,r;
		read(l,r);
		cnt=0;
		for(int j=l;j<=r;++j) b[++cnt]=a[j];
		write(work(cnt));
		putchar('\n');
	}
}
```
