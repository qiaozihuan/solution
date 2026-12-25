## 想法

首先，可以想到，把这题当成一张图。

然后，我发现可以用分块解（时间复杂度能过），然后开始考虑分块。

如果对 $n$ 分块，如果跑着跑着跑出这一块怎么办？答案又要如何统计？所以我先排除了对 $n$ 分块。

考虑对 $m$ 分块，发现每次可以只更新这一块，查询时可以每次都往下一块跳。

## 正确思路

我们可以发现，从 $(x,y)$ 到 $(x,y+1)$ 如果暴力建边，显然是不可以的（TLE+MLE），我们可以不建这些边，如果前面没有建交叉的边，就默认是这类边。

我们考虑修改操作，把横向边和纵向边结合，形成一条斜向边（图中红色部分），可以建反向边（后面有用），找到交换的两个位置的出发点，那么要怎么找呢，对于每个点，如果有反向边（红色），就走反向边，如果没有，就是直接往 $(x,y-1)$ 跳，跳到起点（图中的竖线）之后，然后交换他们的终点（下一条竖线），就可以了，我在代码中定义为 $a$ 数组，$a_{i,j}$ 代表从第 $i$ 块第一列第 $j$ 行开始，跳到第 $i+1$ 块第一列会是第几行，设起点为 $x$，$y$，建斜向边就相当于交换 $a_{i,x}$ 和 $a_{i,y}$
![](https://cdn.luogu.com.cn/upload/image_hosting/9053hjfn.png)

查询时，只需从 $(a,1)$ 出发，一直跳到下一块，直到终点即可。

:::success[ACcode]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,block[100005],l[325],r[325],a[325][100005],siz;
unordered_map<int,int> mp[100005];//反向边
signed main(){
	cin>>n>>m>>q;
	siz=ceil(sqrt(m));//块大小
	for(int i=1;i<=siz;i++){
		l[i]=r[i-1]+1;
		r[i]=i*siz;//每块的左端点和右端点
	}
	for(int i=1;i<=m;i++){
		block[i]=(i-1)/siz+1;//所属块
	}
	for(int i=1;i<=block[m];i++){
		for(int j=1;j<=n;j++){
			a[i][j]=j;//从第i块第1列的j号点出发，到下一块第1列的j号点
		}
	}
	while(q--){
		int op,x,y;
		cin>>op>>x;
		if(op==1){
			cin>>y;
			mp[y+1][x]=1;//建反向边
			mp[y+1][x+1]=-1;
			int t=block[y],u=x,v=x+1,dep=y;
			while(dep!=l[t]){//跑到这一块的第一列
				if(mp[dep].find(u)!=mp[dep].end())u+=mp[dep][u];//没有边就坐标不变，否则就跑边
				if(mp[dep].find(v)!=mp[dep].end())v+=mp[dep][v];//同理
				dep--;
			}
			swap(a[t][u],a[t][v]);//交换位置
		}else{
			for(int i=1;i<=block[m];i++){
				x=a[i][x];//跳到下一块
			}
			cout<<x<<"\n";
		}
	}
    return 0;
}
```
:::
