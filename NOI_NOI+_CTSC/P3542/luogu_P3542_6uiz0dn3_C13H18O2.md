考试的时候遇见了这题，拼尽全力无法战胜。

---

有一个结论：一个节点的值如果能被确定，则一定是能取到的最大值。否则这个节点不被确定。以下记节点 $x$ 能取到的最大值为 $m_x$。

若只考虑一个已经给定了的父节点，和一个未被给定的子节点，假设父节点为 $a_{fa}$，则该子节点能取到的最大值为 $a_{fa}-1$。这是不考虑值被已经确定的节点占用的情况。

一个平凡的技巧，可以用并查集来解决占用的话应该取哪个值的情况。若某个元素 $x$ 被占用，则可以将其指向 $x-1$。

什么时候节点 $x$ 一定不能被确定呢？

1. 存在 $y$，使得 $m_x=m_y$。即两个节点都能取到这个最大值，冲突。

2. 比 $m_x$ 小的值没有被取完，此时无法确定是取 $m_x$ 还是未被取完的值。

总结一下，不妨记 $s_i$ 表示 $\sum \limits _{j=1} ^{n} [m_j\le i]$，对于 $m_x=i$ 的节点，若 $s_{i-1}=i-1$ 且 $s_i=i$，则这个节点能被唯一确定。



```cpp

int n;
std::vector<int>e[1000001];
int rt;
int maxn[1000001];
int fat[1000001];
int cnt[1000001];
int a[1000001];
bool vis[1000001];
inline int find(int x){
	return x==fat[x]?x:fat[fat[fat[fat[fat[fat[fat[fat[fat[fat[fat[fat[x]]]]]]]]]]]];//这里是因为写递归超空间限制了
}

void dfs(int x,int fa){
	cnt[maxn[x]=(a[x]?a[x]:find(maxn[fa]-1))]++;
	for(int i:e[x])
		dfs(i,x);
	return;
}
int main(){
	n=read();
	for(int i=1;i<=n;i++)
		fat[i]=i;
	for(int i=1;i<=n;i++){
		int x,y;
		x=read();
		a[i]=y=read();
		if(x==i)
			a[rt=i]=n;
		else
			e[x].push_back(i);
		if(y)
			fat[y]=y-1;
	}
	dfs(rt,-1);
	for(int i=1;i<=n;i++)
		cnt[i]+=cnt[i-1];
	for(int i=1;i<=n;i++)
		if(cnt[i]==i and cnt[i-1]==i-1)
			vis[i]=true;
	for(int i=1;i<=n;i++)
		if(a[i])
			std::cout<<a[i]<<"\n";
		else if(vis[maxn[i]])
			std::cout<<maxn[i]<<"\n";
		else
			puts("0");
	return 0;
}
```
