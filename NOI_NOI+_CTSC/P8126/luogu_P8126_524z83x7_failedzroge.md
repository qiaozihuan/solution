比较有意思的交互题。题目有一个隐藏的数组 $a_n$，你可以询问 $V$ 轮，每一轮可以问任意两个 $a_i,a_j$ 的大小关系，可以问任意多组但每个数只能被问一次。但是当你询问后，交互库可能随机交换 $a_i,a_j$ 的值，回答以最终交换后的为准。你需要在 $V$ 轮内确定一个排名。满分条件 $n=500,V=50$。

这个随机交换的干扰挺大的，导致一些常用的排序算法都会失效，于是我们想到了平时的体育比赛：每一轮淘汰赛对阵双方临场发挥可能改变结果，但最终的排名一定是按最后一场发挥水平决定的。比如 $4$ 个人比赛的时候，我们先让 $1,2$ 对阵，$3,4$ 对阵，然后胜者和胜者对，败者和败者对，最后 $2,3$ 名再对阵一次，就可以在 $3$ 轮内完全确定名次。这启发我们用类似归并的方式来获得正解。

思考一个并行排序的黑盒算法：我们把 $n$ 补充到 $2^k$ 的形式，先递归执行，确定前一半和后一半的关系，并让前一半正序，后一半逆序。接下来，我们让所有间隔为 $2^{k-1}$ 的数进行比较，并根据结果交换。这样操作之后，我们可以保证前一半的所有数一定都大于后一半，并且每一半内部的数据由于都是对向交换，所以也是大致有序的。接下来一轮我们对比两边内部相差 $2^{k-2}$ 的位置，依此类推，逐渐确定顺序。由于我们始终都是在确定了整体大小的块内进行对比询问，所以随机的交换不会影响最终的结果。总的比较轮次为：$1+2+\dots+k$，当 $n=500$ 时 $k\le 9$，总次数不超过 $45$ 满足题目要求。

具体实现的时候，可以开一个 $L_i$ 钦定数组，表示排名第 $i$ 的是谁，这样当每一轮比较后，我们直接将不满足的 $L$ 数组互换即可，这样写起来比较简单。

注意最终需要从大到小返回排名数组，题目的翻译可能有歧义。

::::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
struct node{
	int x,y; bool z;
};

extern "C" void schedule(int i, int j);
extern "C" std::vector<int> visit();
extern "C" void answer(std::vector<int> r);
extern "C" void solve(int N, int Q) {
	int rd=0,n=1;
	while(n<N){ rd++;n<<=1;}
  	std::vector<int> L(n);
  	for(int i=0;i<n;i++) L[i]=i+1;
  	for(int k=1;k<=rd;++k){
  		for(int j=k-1;~j;j--){
  			int d=1<<j;
  			std::vector<int> qa,qb;
  			std::vector<node> ops;
  			for(int i=0;i<n;i++){
  				if((i&d)==0){
  					int u=i,v=i|d;
  					bool up=((i>>k)&1)==0;  //根据轮次确定升降 
  					ops.push_back({u,v,up});  
  					if(L[u]<=N&&L[v]<=N){
					  	schedule(L[u],L[v]);
					  	qa.push_back(L[u]);qb.push_back(L[v]);
					}
				}
			}
			std::vector<int> ans;
			ans=visit();
			int ans_idx=0;
			for(auto op:ops){
				int u=op.x;
				int v=op.y;
				bool up=op.z,agb;
				if(L[u]<=N&&L[v]<=N) agb=ans[ans_idx++];
				else if(L[u]<=N&&L[v]>N) agb=0;
				else agb=1;
				if(up==agb) std::swap(L[u],L[v]);
			}
		}
	}
	while(L.size()>N) L.pop_back();
	std::reverse(L.begin(),L.end());
	answer(L);
}
```
::::
