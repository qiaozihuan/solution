我咋这么颓。

noip 考前三天，~~信不信会考倍增并查集~~，祝 rp++！

### 题意简述
给定一个长度为 $n$ 的序列 $a$，要求你给出一个序列 $s$ 满足：

- 对于每一个 $a_i$，要求序列 $s$ 的两个子序列
  $s_1s_2\cdots s_{a_i}$ 和
  $s_{i-a_i+1}s_{i-a_i+2}\cdots s_i$
  完全相同。
  
- 字典序最小。
  
- 不同元素数量最多。

### 思路分析

先考虑暴力，暴力遍历 $[1,a_i]$ 中的每一个数，然后使用并查集合并其与 $[i-a_i+1,i]$ 区间中对应的数，使其变成一个等价类。

输出答案时，对于每个等价类内部按照最小下标，从小到大分配权值。

考虑倍增优化。

设 $fa_{i,j}$ 表示起点为 $i$，长度为 $2^j$ 的区间所对应的并查集节点，用于维护子区间之间的等价关系。

我们先考虑弱化版，如何合并两个长为 $2^j$ 的区间。

我们考虑构建一个函数 $un(x,y,k)$ 来合并区间 $[x,x+2^j-1]$ 与 $[y,y+2^j-1]$。

考虑直接合并节点 $fa_{x,j},fa_{y,j}$，然后递归处理 $un(x,y,j-1)$ 和 $un(x+2^{j-1},y+2^{j-1},j-1)$

你注意到时间还是有问题，考虑优化，若 $fa_{x,j},fa_{y,j}$ 在此前已经在一个等价类中，那么显然子结点也已经属于同一个等价类，直接返回即可。

于是每个节点都只会至多合并一次，时间对了。

考虑如何扩展到正常区间。

你考虑类似 ST 表的想法，对于一段区间 $[l_1,r_1]$ 和 $[l_2,r_2]$，取最大的 $j$ 使得 $2^j\le r-l+1$。

于是我们递归合并 $un(l_1,l_2,j)$ 和 $un(r_1-2^j+1,r_2-2^j+1,j)$，由于 $2^{j+1}>r-l+1$，所以左右两个长度为 $2^j$ 的区间一定存在交集，且并集恰好覆盖原区间。

由于两个原区间的对应关系具有相同的偏移量，重复合并不会产生问题。

最后从左往右扫描位置，对于每个遍历到的新等价类贪心分配最小的不同权值即可。

结合路径压缩和按大小合并，总复杂度为：$O(n\log n\alpha(n))$，代码实现是简单的。

### 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
int fa[N][25],sz[N][25];
int find(int x,int id){
	return fa[x][id]==x?x:fa[x][id]=find(fa[x][id],id);
}
void un(int x,int y,int k){
	int X=x,Y=y;
	// cout<<x<<" "<<y<<"\n";
	x=find(x,k),y=find(y,k);
	// cout<<x<<" "<<y<<"\n";
	if(x==y)return;
	if(sz[x][k]<sz[y][k])swap(x,y);
	fa[y][k]=x;
	sz[x][k]+=sz[y][k];
	if(!k)return;
	un(X,Y,k-1);
	un(X+(1<<(k-1)),Y+(1<<(k-1)),k-1);
}
int n,a[N],lg[N],id[N];
void _main(){
	cin>>n;
	lg[0]=-1;
	for(int i=1;i<=n;i++)lg[i]=lg[i/2]+1;
	for(int j=0;j<=20;j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			fa[i][j]=i;
			sz[i][j]=1;
		}
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
		int x=a[i];
		if(!x)continue;
		int j=lg[x];
		un(1,i-x+1,j);
		un(x-(1<<j)+1,i-(1<<j)+1,j);
    	// cout<<x<<" "<<i-x+1<<" "<<j<<"\n";
	}
	int cnt=0;
	for(int i=1;i<=n;i++){
		int x=find(i,0);
		if(!id[x])id[x]=++cnt;
		cout<<id[x]<<" ";
	}
	cout<<"\n";
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T=1;
	while(T--)_main();
	return 0;
}
```
