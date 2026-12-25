2026-1-8

[题目](https://www.luogu.com.cn/problem/P14891)

发现经过一次操作后一定会变成一颗二叉树。

::::info[初始想法]
按左儿子把树剖成链，每条轻边到链底的距离的最大值为答案。
::::
但是它错了。

但是这个发现可以启发我们。

在一次操作后的树上，我们继续模拟操作。

对于一个右节点，它要从父节点向下爬。

发现它一点会遍历父节点的左儿子的子树中的所有点，

因为父节点的左儿子的子树中的右子树一定比它先到底。

答案即所有左兄弟的大小的最大值。

考虑实现：

对于一个子树，如果它已经做了贡献，那么它的子集就不会再为答案。

用并查集合并，`tag`标记即可。

如果新加点的左兄弟还没有做贡献，那么遍历再缩在一起即可。
::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int top[N],t[N],nxt[N],mx;
int find(const int x){return top[x]<0?x: top[x]=find(top[x]);}
void merge(const int x,const int y){
	if(x!=y) top[y]+=top[x],top[x]=y;
	mx=max(mx,-top[y]);
}
bitset<N> tag;
void dfs(const int x,const int rt){
	merge(find(x),rt),tag[x]=1;
	for(int y=t[x];y;y=nxt[y]) dfs(y,rt);
	t[x]=0;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n;
	cin>>n,n++,top[1]=-1;
	for(int i=2,fa;i<=n;i++,cout<<mx<<"\n"){
		cin>>fa,top[i]=-1;
		if(!tag[fa]){
			if(t[fa]) dfs(t[fa],t[fa]);
			nxt[i]=t[fa],t[fa]=i;
		}else merge(i,find(fa)),tag[i]=1;
	}
}
```
::::
