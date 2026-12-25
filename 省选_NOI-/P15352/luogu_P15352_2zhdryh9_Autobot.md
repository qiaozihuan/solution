很显而易见的做法就是将一个操作 $(l,r,len)$，转化为对于 $0\le i< len$，在 $l+i$ 和 $r+i$ 之间连一条边。则询问转化为查询 $x$ 所在联通块中点的最小值与最大值。连边过程用并查集维护即可。

这样做的问题是需要连边的数量可达到 $O(qn)$，导致时间超限。

可以发现区间的合并不能枚举区间内的每一个元素。同样的考虑类似并查集连边的思路，但不同的是我们进行这个区间的合并，而区间的表示形式我们可以采用类似 st 表的方法。

具体的，设 $f_{p,x}$ 表示对于 $[x,x+2^p-1]$ 这个区间所对应的并查集数组。 

合并时，我们用 $(p,l,r)$ 这个三元组表示合并 $[l,l+2^p-1]$ 和 $[r,r+2^p-1]$。

对于一个操作 $(l,r,len)$，设 $t=\log len$，类似 st 表的查询，进行 $(t,l,r)$ 和 $(t,l+len-2^t,r+len-2^t)$。

对于查询，我们需要知道具体的每个点的并查集数组，因此我们还需要将整个区间的合并信息传递下去。具体来说，将 $(p,l,r)$ 拆分成 $(p-1,l,r)$ 和 $(p-1,l+2^{p-1},r+2^{p-1})$。

这样的好处就是可以将重复的情况考虑出并踢掉，有效避免了重复的连边。把每一个区间看作点，有 $O(n\log n)$ 级别个，因此连边数也是 $O(n\log n)$ 级别。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,f[22][200010],minn[200010],maxx[200010];
int lg[200010];
int gf(int p,int x){
	if(f[p][x]==x)return x;
	f[p][x]=gf(p,f[p][x]);
	return f[p][x];
}
void merge(int p,int l,int r){
	int x=gf(p,l),y=gf(p,r);
	if(x==y)return ;
	if(p==0){
		f[0][x]=y,maxx[y]=max(maxx[y],maxx[x]);
		minn[y]=min(minn[y],minn[x]);
	}
	else f[p][x]=y,merge(p-1,l,r),merge(p-1,l+(1<<(p-1)),r+(1<<(p-1)));
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=2;i<=n;i++)lg[i]=lg[i/2]+1;
	for(int i=1;i<=n;i++)minn[i]=maxx[i]=i;
	for(int i=0;i<=20;i++)
		for(int j=1;j<=n;j++)f[i][j]=j;
	while(q--){
		int op;
		scanf("%d",&op);
		if(op==1){
			int x;
			scanf("%d",&x);
			printf("%d %d\n",minn[gf(0,x)],maxx[gf(0,x)]);
		}
		else {
			int l,r,len,t;
			scanf("%d%d%d",&l,&r,&len);
			t=lg[len],merge(t,l,r),merge(t,l+len-(1<<t),r+len-(1<<t));
		}
	}
	return 0;
}
```
