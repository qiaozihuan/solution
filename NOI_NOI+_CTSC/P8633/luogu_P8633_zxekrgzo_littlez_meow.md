一道 Pólya 定理入门级应用题。

[题目指路](https://www.luogu.com.cn/problem/P8633)。

如果你还不会 Pólya 定理，请看[这里](https://www.luogu.com.cn/blog/littleZ-meow-0v0/p4980-mu-ban-polya-ding-li-ti-xie)。

## 建模

首先，看到题面里有什么“变换”“本质不同”“染色”，就可以想到 Pólya 定理。而使用 Pólya 定理，最关键的一步是群论建模。

根据题目中的输入形式，我们可以把玩具看成一个图，然后对其节点染色。

把 Pólya 定理拿出来，我们一个一个找变量的意义：

$$|X/G|=\dfrac 1{|G|}\sum\limits_{g\in G}|D|^{c(g)}$$

$D$ 非常清晰，就是颜色集合，$|D|=k$。

$X$ 也不难想，为给出的图在染色后的所有情况的集合，而等价类个数 $X/G$ 就是题目要的本质不同方案数。

关键在于这个置换群 $G$。它肯定是作用在节点上所有置换组成的群的子群。但是不是任意一种置换都可以呢？显然不是。对于某些置换，在节点上作用后，会导致本来有的边在不应出现的地方出现。因此，我们要的置换 $P=(p_1,p_2,\cdots,p_n)$ 应该满足若原图中存在边 $(u,v)$，则也应存在边 $(p_u,p_v)$。这样，变换前后的两张图就是同构的，没有边处于不该在的位置。我们只要枚举全部置换，然后对每两个点判断边的存在性是否改变就可以了。

举个例子，样例中的 $(1,1,2)$ 与 $(2,1,1)$ 本质相同就是作用了置换 $(3,2,1)$。图中原本有的边 $(1,2)$ 和 $(2,3)$ 在置换后仍然存在。

最后是拆成循环置换个数 $c(g)$ 的求法。回忆我们的证明过程，对于一个置换 $P=(p_1,p_2,\cdots,p_n)$，我们连 $n$ 条边 $(i,p_i)$，组成的环循环置换。因此，循环置换的个数就是环的个数。遍历一次图就可以了。

枚举所有置换 $O(n!)$，判断置换是否合法 $O(n^2)$；每次求循环置换 $O(n)$，一共求 $|G|$ 次。总的时间复杂度是 $O(n!\cdot n^2+n|G|)$。

## 附上代码

因为实现奇特导致常数巨大，不得不开 O2，接近最劣解。

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define ll long long
#define _ 0
using namespace std;
const int MOD=1e4+7;
inline ll qpow(ll base,int expo){
	ll res(1);
	while(expo){
		if(expo&1) res=res*base%MOD;
		base=base*base%MOD;
		expo>>=1;
	}
	return res;
}
int n,m,k;
bitset<11>edge[11];
bitset<11>book;
int permutation[11],sizeG,ans;
inline void bfs(int bg){
	queue<int>q;
	q.push(bg);
	book[bg]=1;
	while(!q.empty()){
		int now=q.front();
		q.pop();
		int i=permutation[now];
		if(book[i]) continue;
		book[i]=1;
		q.push(i);
	}
	return;
}
inline int calc(){
	int cnt(0);
	book.reset();
	F(i,1,n) if(!book[i]) ++cnt,bfs(i);
	return cnt;
}
void dfs(int step){
	if(step==n+1){
		F(i,1,n) F(j,i+1,n) if(edge[i][j]!=edge[permutation[i]][permutation[j]]) return;
		++sizeG;
		ans=(ans+qpow(k,calc()))%MOD;
		return;
	}
	F(i,1,n){
		if(book[i]) continue;
		book[i]=1,permutation[step]=i;
		dfs(step+1);
		book[i]=0;
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	F(i,1,m){
		int a,b;
		cin>>a>>b;
		edge[a][b]=edge[b][a]=1;
	}
	dfs(1);
	cout<<ans*qpow(sizeG,MOD-2)%MOD;
	return ~~(0^_^0);
} 
```
不喜勿喷 awa~

顺带一提，样例解释中的 $(2,2,1)$ 似乎是与 $(1,2,2)$ 本质相同，而不是 $(2,1,2)$。
