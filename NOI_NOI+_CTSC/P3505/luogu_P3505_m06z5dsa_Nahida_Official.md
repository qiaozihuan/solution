首先这道题不需要最短路，完全可以贪心做。

简化题意的话其实就是在一个 $n$ 个点的无向图中添加若干条边，让节点 1 和节点 2 的边大于等于 5 条。

先说这道题的解法：把点分成 4 层，第 1 层是节点 1，第 4 层是节点 2，第 2 层是与节点 1 相邻的节点，第 3 层是与节点 2 相邻的节点，在这样分层之后容易证明可以让节点 1 和节点 2 的距离最短，刨掉节点 1 和节点 2，令第 $i$ 层的节点数量是 $d_i$，我们可以得出中间边数 $cnt$ 为

$$cnt=\frac{1}{2}((\sum_{i=2}^{3}(d_i-1+2 \times d_{i-1}) \times d_i)+d_1 \times (d_1+1)+d_4 \times (d_4+1+2 \times d_3))$$

什么？看不懂？那给你展开：

$$cnt=d_1+d_1 \times d_2+d_2 \times d_3+ d_3 \times d_4+d_4+\frac{1}{2}\sum_{i=1}^4 (d_i \times (d_i-1))$$

至于怎么得出来的？乘法原理，画一个图，分成四层然后设每一层有 $d_i$ 条边，然后自己手搓一下。

至于图？我的图太丑了，看看其他大佬的图 ~~（并不是懒得画）~~。

那空点（没有连边）怎么办？放到中间层不就好了。

最后答案就是 $cnt-m$。

先不放代码，我们来思考一个问题：如果题面有变，我们分的层数是 $k$，那我们应该怎么做？

这道题中间层只有两层，所以游离点放到 2 层和 3 层就好了，但是如果层数多了，我们可以吧游离点放到和 1 层，$k$ 层相邻的层里再取较大值，那怎么统计？

去看我上面的展开可以发现可以把乘法原理的式子拎出来加到后面的每一项里面，这样我们就得出来一个式子，中间层可以循环加处理，两边层单独处理一下：

$$cnt_k=\sum_{i=2}^{k-1}((d_{k_i}-1+2 \times d_{k_{i-1}}) \times d_{k_i})+d_{k_1} \times (d_{k_1}+1)+d_{k_4} \times (d_{k_4}+1+2 \times d_{k_3})$$

这样对于 $k$ 层的处理也就完成了。

我的代码是基于下面的简化式子写的，并且由于是链式前向星，写起来比较麻烦，调了好几遍。

## Code：
```cpp
#include<bits/stdc++.h>
//#define int long long
#define Sangonomiya signed
#define Kokomi main()
#define Love return
#define Nahida 0
#define Forever ;
#define IOS cin.tie(nullptr)->sync_with_stdio(false)
#define cin std::cin
#define cout std::cout
const int N=2e6+5;
int n,m,ans;
int f[N],U[N],dot;
int seto[N];
int in=4;//if in=more?
int count(int T){
	int ans=0;
	for(int i=2;i<=T;i++){
		ans+=seto[i]*(seto[i]-1+seto[i-1]*2);
	}
	return (seto[1]*(seto[1]+1)+2*seto[T]+ans)/2;
}
struct node{
	int next,v;
};
node G[N<<1];
int head[N],cnt;
void add(int u,int v){
	G[++cnt].next=head[u];
	G[cnt].v=v;
	head[u]=cnt;
}
Sangonomiya Kokomi{
	IOS;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		add(u,v);
		add(v,u);
	}
	for(int i=head[1];i;i=G[i].next){
		int u=G[i].v;
		f[u]=1;
		for(int j=head[u];j;j=G[j].next){
			int v=G[j].v;
			if(!f[v]&&v!=1){
				f[v]=2;
			}
		}
	}
	for(int i=head[2];i;i=G[i].next){
		int u=G[i].v;
		f[u]=4;
		for(int j=head[u];j;j=G[j].next){
			int v=G[j].v;
			if(!f[v]&&v!=2){
				f[v]=3;
			}
		}
	}
	for(int i=3;i<=n;i++){
		if(f[i]){
			U[f[i]]++;
		}else{
			dot++;
		}
	}
	if(U[in]>U[1]){
		for(int i=1;i<=in;i++){
			seto[i]=U[i];
			if(i==in-1) seto[i]+=dot;
		}
		cout<<count(in)-m;
	}else{
		for(int i=1;i<=in;i++){
			seto[i]=U[i];
			if(i==2) seto[i]+=dot;
		}
		cout<<count(in)-m;
	}
	Love Nahida Forever;
}
```

所以说，做完一道题找找普适规律或者想一下更大规模数据怎么做是对于我们有巨大帮助的。

> 虽然很多问题的时间复杂度是有下界的，但从某种程度上说，算法的设计、优化是永无止境的。读者不应被已有的思维束缚，或只满足于得到 AC，而是应该尽可能地挖掘、总结一个模型的相关性质，探究其本质。--李煜东
