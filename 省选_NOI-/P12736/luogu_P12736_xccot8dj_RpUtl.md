貌似是典题，但是我不会。

用无向边来表示相等关系，操作实际上是两个区间逐位连边。

直接连复杂度为 $O(nm)$，所以肯定要优化的。

考虑用 ST 表优化建图，ST 表上第 $i$ 层的节点 $j$ 代表 $[i,i+2^j-1]$，如果 $u,v$ 是同一层的节点，则 $u,v$ 连边表示两个点对应区间内的位置逐位连边。

这样区间连边操作可以在 ST 表上每一层维护一个并查集，通过 $O(m)$ 的合并次数来完成连边。

不过我们最终要将每一层的连通性信息下传到第 $0$ 层，所以考虑从上到下下传传递关系，若 $u,v$ 在第 $i$ 层连通，则让 $[u,u+2^{i-1}-1],[v,v+2^{i-1}-1]$ 和 $[u+2^{i-1},u+2^i-1],[v+2^{i-1},v+2^i]$ 之间连边。

这样我们就把第 $i$ 层的传递关系下传到第 $i-1$ 层了，每一层的 $n$ 个位置都会下传标记，所以忽略并查集的复杂度，最终复杂度为 $O(n\log n)$。

```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int N=5e5+10;
int f[20][N],n,m,logn[N],ans;
int found(int o,int x){
	return f[o][x]==x?x:f[o][x]=found(o,f[o][x]);
}
void merge(int o,int x,int y){
	int u=found(o,x),v=found(o,y);
	if(u==v)return;f[o][v]=u;
}
int main(){
	scanf("%d %d",&n,&m);
	for(int i=0;i<=19;i++){
		for(int j=1;j+(1<<i)-1<=n;j++){
			f[i][j]=j;
		}
	}
	logn[0]=-1;
	for(int i=1;i<=n;i++){
		logn[i]=logn[i/2]+1;
	}
	int l,r,L,R,d,a,b,len;
	while(m--){
		scanf("%d %d %d",&a,&b,&len);
        l=a,r=a+len-1,L=b,R=b+len-1;
		d=logn[r-l+1];merge(d,l,L);
		merge(d,r-(1<<d)+1,R-(1<<d)+1);
	}
	for(int i=19;i>=1;i--){
		for(int j=1;j+(1<<i)-1<=n;j++){
			int u=j,v=j+(1<<(i-1)),f=found(i,j);
			int x=f,y=f+(1<<(i-1));
			merge(i-1,u,x),merge(i-1,v,y); 
		}
	}
	for(int i=1;i<=n;i++){
		if(found(0,i)==i)ans++;
	}
	printf("%d\n",ans);
	return 0;
} 
```
