非常好线性做法。

---

显然可以分成左边降序，右边升序两部分。

考虑维护左部分的值，则右部分的值只需要将剩余的从小到大排列即可。

左部分的大小很好维护，每次变化的大小即为 $q_i$ 与左部分右端点之间的距离。

$p_i$ 决定了是加元素还是删元素。显然加元素一定是右部分中最小的若干个，减元素也一定是左部分中最小的若干个。

考虑具体维护左部分中的元素，显然是一些区间组成的。

加元素时，用新增的元素填补原来的区间之间的空隙，并合并相邻的区间。

减元素时，从小到大枚举区间删去。

合并区间也可视为删除后新增一个。那么每个区间只会被删除一次，每次加减元素最多新增一个区间。

复杂度为 $\operatorname{O}(n+m)$。

---


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+26;
int n,m,cnt,p,q,pq,stl[maxn],str[maxn],top;
int main(){
	scanf("%d%d",&n,&m);
	while(m--){
		scanf("%d%d",&p,&q);
		pq=q-cnt-p;
		if(p&&pq<0){
			cnt+=pq;
			while(top&&str[top]+pq<stl[top]){
				pq+=str[top]-stl[top]+1;
				top--;
			}
			stl[top]-=pq;
		}
		else if(!p&&pq>0){
			cnt+=pq;
			str[top+1]=0;
			while(top&&stl[top]-1-str[top+1]<=pq){
				pq-=stl[top]-1-str[top+1];
				top--;
			}
			stl[++top]=1;
			str[top]+=pq;
		}
	}
	for(int i=1;i<=top;i++)
		for(int j=str[i];j>=stl[i];j--)
			printf("%d ",j);
	str[top+1]=0;
	for(int i=top;i;i--)
		for(int j=str[i+1]+1;j<stl[i];j++)
			printf("%d ",j);
	for(int i=str[1]+1;i<=n;i++)
		printf("%d ",i);
	return 0;
}
```
