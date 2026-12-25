## 1

定义一次操作为，同时反转一个位置本身及其上下左右的格子。

定义一次全局操作为，同时操作矩形中的所有 $1$，也就是把这个矩形视为生成新矩形的操作方案。

打表发现**答案即为对输入矩阵进行 $2^{n-1}-1$ 次全局操作**。

使用 $n$ 个大小为 $n$ 的 bitset 模拟题目的操作，即进行上下左右平移并异或上本身，直接通过。

复杂度为 $O(n^3/\omega)$，最慢点 546ms。

:::info[代码]
```cpp
constexpr int _=2055;
int n,m,a[_][_],c[_][_];
int L[_],R[_];
std::bitset<_>ff[2][_];int cur;
#define f ff[cur]
#define g ff[cur^1]
void C(){
	cur^=1;
	for(int i=0;i<m;++i){
		f[i]=g[i];
		f[i]^=g[i]>>1;
		if(g[i][0])f[i][m-1].flip();
		f[i]^=g[i]<<1;
		if(g[i][m-1])f[i][0].flip();
		f[i]^=g[L[i]];
		f[i]^=g[R[i]];
		f[i].reset(m);
	}
}
std::vector<std::pair<int,int> >ans;
int main(){
	rd(n);m=1<<n;
	for(int i=0;i<m;++i)L[i]=i-1,R[i]=i+1;
	R[L[0]=m-1]=0;
	for(int i=0,x;i<m;++i)for(int j=0;j<m;++j){
		rd(x);if(x)f[i].set(j);
	}
	for(int T=1;T<m/2;++T)C();
	for(int i=0;i<m;++i)for(int j=0;j<m;++j)
		if(f[i][j])ans.push_back({i,j});
	printf("%d\n",ans.size());
	for(auto pr:ans)printf("%d %d\n",pr.first,pr.second);
}
```
:::

## 2

尝试证明这个结论，也就是，**对于任意局面，进行 $2^{n-1}$ 次全局操作后仍为其本身**。

首先，每个位置各自独立，不妨考虑只有单个 $1$，剩下的位置全为 $0$ 的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/q3jgpr24.png)

箭头指向的局面为，从初始局面（即只有一个 $1$ 的局面），进行了箭头上标的数字的全局操作后所达成的局面。（最后一步的 $2^{m-1}$ 为 $2^{n-1}$，因为画图的时候把 $n,m$ 搞反了）

进行 $2^k$ 次操作后，局面会形成 $1$ 本身以及上下左右距离 $2^k$ 各一个 $1$。可由 $2^{k-1}$ 的局面归纳得到（左上、左下、右上、右下均消掉了）。

进行了 $2^{n-1}$ 次操作后，图中的蓝色两个点，红色两个点实质为同一个点，分别抵消，于是只剩下原来的 $1$ 本身。
