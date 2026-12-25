### 思路
首先容易想到每次操作都只用考虑一个位置，那么可以把每个操作拆开成 $len$ 个交换操作，每个操作可以把某两个位置的数交换。

然后容易想到用并查集来方便的合并两个位置，顺便记录一下答案就行了。

但是 $Q$ 个事件每个都有 $N$ 个交换操作，时间复杂度就是 $O(QN\alpha(QN))$ 的，无法通过，考虑优化。

发现有大部分交换操作是重复的，所以可以考虑通过倍增的方法把已经合并过的操作给跳过。

具体来讲，把并查集分成 $\log_2n$ 层，第 $i$ 层第 $j$ 个位置表示 $[j,j+2^i)$ 的区间。同一层的两个区间相连代表两个区间可以互相交换。

每个操作 $(l,r,len)$ 都可以拆成两个操作，定义 $k=2^{\lfloor\log_2len\rfloor}$，那么就把 $(l,r,len)$ 拆成 $(l,r,k)$ 和 $(l+len-k,r+len-k,k)$，拆开后的两个区间包含了原来的区间，所以对答案没有影响。

每个操作 $(l,r,k)$ 都先把对应的区间连上，如果已经连上了就退出，否则就递归到 $(l,r,\frac{k}{2})$，$(l+\frac{k}{2},r+\frac{k}{2},\frac{k}{2})$，直到 $k=1$。

最后查询的答案就是在 $[x,x]$ 这个区间的答案了。

每层最多会被合并 $O(n)$ 次，一共有 $\log_2n$ 层，均摊下来时间复杂度就是 $O(n\log_2n\alpha(n\log_2n))$。

记得注意空间限制，数组不能用 `long long`。

### 代码

```cpp
//#pragma GCC optimize("Ofast","inline")
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10,LOG=18;
int f[LOG][N];//当 f[i][j] 是根节点时，存的是负数，绝对值是集合大小。否则存的是父节点的编号。
int mi[N],mx[N],log_2[N];
int n,q;
int find(int d,int u)
{
	return f[d][u]<0?u:f[d][u]=find(d,f[d][u]);
}
void merge(int d,int x,int y)
{
	x=find(d,x),y=find(d,y);
	if(x==y) return;
	if(f[d][x]>f[d][y]) swap(x,y);
	f[d][x]+=f[d][y],f[d][y]=x;
	if(!d) mi[x]=min(mi[x],mi[y]),mx[x]=max(mx[x],mx[y]);
	else merge(d-1,x,y),merge(d-1,x+(1<<(d-1)),y+(1<<(d-1)));
}
void log2_init()
{
	log_2[0]=-1;
	for(int i=1;i<=n;i++) log_2[i]=log_2[i>>1]+1;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	log2_init();
	memset(f,-1,sizeof(f));
	for(int i=1;i<=n;i++) mi[i]=mx[i]=i;
	int op,x,y,z;
	while(q--)
	{
		cin>>op>>x;
		if(op==1)
		{
			x=find(0,x);
			cout<<mi[x]<<" "<<mx[x]<<"\n";
		}
		else
		{
			cin>>y>>z;
			int lg=log_2[z];
			merge(lg,x,y),merge(lg,x+z-(1<<lg),y+z-(1<<lg));
		}
	} 
	return 0;
}
/*
5 3
2 3 4 1
1 5
1 3

5 5
3 4

9 2
2 1 7 2
1 2

2 8
*/
```
