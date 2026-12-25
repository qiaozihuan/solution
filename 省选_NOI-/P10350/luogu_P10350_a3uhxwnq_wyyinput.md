好题。完全看不出来这是并查集。只能说我还是太弱了。

考虑答案如何产生。当 $m$ 个人中刚好有 $m$ 台电脑时，答案为 `1`。反之，答案为 `?`。需特判 $m$ 是否为 $1$。如果是，一定能确定这个人没有电脑。

考虑如何维护哪些人有几台电脑，容易想到并查集。~~其实一点都不容易想到。~~ 对于 `+` 操作，判断两人是否在同一连通块。如果是，这个连通块内的所有人都有电脑；如果不是，就合并两个连通块。对于 `-` 操作，不用删除节点，可以新开一个节点，并把原节点的电脑数减 $1$。因为这个人以前一定有电脑。对于 `?` 操作，按照上文方法判断。

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+1;
const int Q=1e6+1;
int n,q;
int id[N];
int fa[N+Q],siz[N+Q];
int ans[N+Q];
char c[1];
int x,y;
int idx;
int find(int x){
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++){
		fa[i]=i;
		id[i]=++idx;
		siz[i]=1;
	}
	while(q--){
		scanf("%s",c);
		if(c[0]=='+'){
			int x,y;
			scanf("%d%d",&x,&y);
			x=id[x];
			y=id[y];
			int fx=find(x),fy=find(y);
			if(fx==fy){
				ans[fx]=1;
			}
			else{
				ans[fy]|=ans[fx];
				fa[fx]=fy;
				siz[fy]+=siz[fx];
				siz[fx]=0;
			}
		}
		else if(c[0]=='-'){
			int x,xx;
			scanf("%d",&x);
			xx=x;
			x=id[x];
			int fx=find(x);
			--siz[fx];
			id[xx]=++idx;
			fa[idx]=idx;
			siz[idx]=1;
		}
		else{
			int x;
			scanf("%d",&x);
			x=id[x];
			int fx=find(x);
			if(siz[fx]==1) printf("%d",ans[fx]);
			else if(ans[fx]) putchar('1');
			else putchar('?');
		}
	}
	putchar('\n');
	return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/233275117)。
