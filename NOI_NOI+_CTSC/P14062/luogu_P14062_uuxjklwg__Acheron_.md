验题人题解。

在评论区征集难度。

## 思路

考虑简化一下 $k$ 级排序的操作。

发现一个排列有序的充要条件：

对于每个 $i\in[1,n]$，把 $\le i$ 的数变成 $0$，把 $>i$ 的数变成 $1$，序列都是有序的。

于是可以把序列转 01，对于每种情况求第一次有序的时间的最大值即可。

那么转 01 有什么好处？

对于一个逆序对 $(i,j)$，满足 $i<j,a_i>a_j$，定义其间隔为 $j-i$。那么对于 01 序列，间隔最大的逆序对只有唯一一个。

可以反证，假设最大间隔为 $len$，存在两个逆序对 $(i,i+len),(j,j+len)$，其中 $i<j$。那么 $(i,j+len)$ 一定是一个间隔更大的逆序对。

然后我们再考虑排序操作。令当前最大间隔为 $len$。

对于 $k>len$ 级排序，序列一定不变。

对于 $k=len$ 级排序，相当于交换最大间隔逆序对。交换完后 $len$ 一定变小，于是会继续重复。

所以，对于 01 序列，每次操作要么让它不变，要么交换最大间隔逆序对。因此，我们可以每次找到最大间隔逆序对，然后删掉它。假设最后一次删掉的是 $(i,j)$，那么其一定在第 $j-i$ 级排序后有序。

至于找到最大间隔逆序对，相当于从左往右找第一个 $1$，从右往左找第一个 $0$。

于是就有暴力 $O(n^2)$ 做法了。

发现每次只把序列中的一个 $1$ 变成 $0$，改动很小，考虑维护其答案的变化。

记当前序列最后一个删掉的逆序对是 $(l,r)$，考虑 $l,r$ 的变化。分讨后可以发现，$l$ 只会变成其前一个或后一个 $1$ 的位置，$r$ 只会变成其前一个或后一个 $0$ 的位置。于是可以用 set 之类的数据结构维护，做到 $O(n\log n)$。

发现维护删除，找前驱后继可以使用链表。但是这里涉及插入。于是可以倒着先跑一遍删除，找到删除时对应的位置，就能够 $O(1)$ 加入了。

复杂度 $O(n)$。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e6+5;
int t,n,x,l,r,ans,a[N],prv[N][2],nxt[N][2],rem[N];
void del(int x,int v){
	prv[nxt[x][v]][v]=prv[x][v];
	nxt[prv[x][v]][v]=nxt[x][v];
}
void add(int pr,int x,int v){
	int nx=nxt[pr][v];
	nxt[pr][v]=x;
	prv[nx][v]=x;
	prv[x][v]=pr;
	nxt[x][v]=nx;
}
int main(){
	scanf("%d",&t);
	while(t--){
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			scanf("%d",&x);
			a[x]=i;
		}
		for(int i=0;i<=n+1;i++){
			prv[i][0]=prv[i][1]=i-1;
			nxt[i][0]=nxt[i][1]=i+1;
		}
		for(int i=n;i>=1;i--){
			rem[i]=prv[a[i]][0];
			del(a[i],0);
		}
		l=ans=0;
		r=n+1;
		for(int i=1;i<=n;i++){
			if(a[i]<=l){
				if(nxt[l][1]<r) l=nxt[l][1];
				else{
					r=nxt[r][0];
					if(a[i]==l) l=prv[l][1];
				}
			}
			else if(l<a[i]&&a[i]<r){
				if(nxt[l][1]<a[i]){
					l=nxt[l][1];
					r=a[i];
				}
			}
			else{
				if(nxt[l][1]<r) l=nxt[l][1];
				else if(a[i]<nxt[r][0]) r=a[i];
				else r=nxt[r][0];
			}
			del(a[i],1);
			add(rem[i],a[i],0);
			ans=max(ans,n-r+l);
		}
		printf("%d\n",ans);
	}
	return 0;
}
```
