神秘构造。

形式化题意：给定 $n$ 个 $\mathbb{F}_2^m$ 中的向量，其中 $m=3n-3$（即 $m$ 维的 $01$ 向量），保证整体线性无关，选出其中一部分向量使其异或和中 $1$ 的位数在 $[n,m-n+1]$ 之间。

首先我们容易想到求出线性基，设线性基中元素的最高位从大到小排序为 $h_1,\dots,h_n$，则接下来可以用高斯消元把 $i<j$ 的基的第 $h_j$ 位消成 $0$。在求基的过程中我们同时可以维护出基中的每个元素是由原序列中哪些向量求和得来的。

那么在这样的基中，第 $i$ 个元素的第 $h_j(j\neq i)$ 位均为 $0$，因此其 $1$ 的位数不超过 $m-n+1$。若存在一个元素中 $1$ 的位数不少于 $n$，直接取这个元素即可。否则所有元素中 $1$ 的位数均不超过 $n-1$，这时我们一个一个将基中元素加入答案中，由于基中所有元素求和后每个 $h_i$ 位上均为 $1$，至少有 $n$ 个，故总有一个时刻 $1$ 的位数第一次不少于 $n$，又由于这次加入的元素 $1$ 的位数不超过 $n-1$，而上一个时刻的答案 $1$ 的位数不超过 $n-1$，故此时答案 $1$ 的位数不超过 $n-1+n-1=m-n+1$，故这是一组满足要求的构造。

用 bitset 优化，时间复杂度 $O(\frac{n^3}w)$，空间复杂度 $O(n)$。

Code:
```cpp
int n,m,fl;
char c[3007];
int id[1003];
int vs[3007];
int ht[1003];
bitset<3007>s[1003];
bitset<3007>b[1003],res;
bitset<1003>v[1003],ans;
inline bool cmp(int x,int y){
	return ht[x]<ht[y];
}

inline void solve(){
	cin>>n;m=n*3-3;
	for(int i=1;i<=n;++i){
		cin>>c;id[i]=i;
		for(int j=0;j<m;++j)
			s[i][j]=c[j]^'0';
	}for(int i=1,t;i<=n;++i){
		b[i]=s[i];v[i][i]=1;
		t=b[i]._Find_first();
		while(vs[t])
			b[i]^=b[vs[t]],v[i]^=v[vs[t]],\
			t=b[i]._Find_first();
		vs[t]=i,ht[i]=t;
	}sort(id+1,id+n+1,cmp);
	for(int _i=2,i;_i<=n;++_i){
		i=id[_i];
		for(int _j=1,j;_j<_i;++_j){
			j=id[_j];
			if(!b[j][ht[i]])continue;
			b[j]^=b[i];v[j]^=v[i];
		}
	}fl=0;
	for(int i=1,t;i<=n;++i){
		t=b[i].count();
		if(t>=n&&t<=m-n+1){
			fl=1;res=b[i];ans=v[i];
			break;
		}
	}if(!fl){
		for(int _i=1,i,t;_i<=n;++_i){
			i=id[_i];if(res[ht[i]])continue;
			res^=b[i];ans^=v[i];
			t=res.count();
			if(t>=n&&t<=m-n+1)break;
		}
	}
	cout<<ans.count()<<"\n";
	for(int i=1;i<=n;++i)
		if(ans[i])cout<<i<<" ";
}
```
