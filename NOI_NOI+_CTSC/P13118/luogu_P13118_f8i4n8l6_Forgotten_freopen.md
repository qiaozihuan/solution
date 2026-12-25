~~不敢再续写了，怕过多无关内容。~~

细节超多的图论~~史~~题。模拟赛考了这道题，差点场切，结果数据太水了直接加强重测，挂成史了，怒调一下午……

于是决定发篇题解造福后人 qwq

# 题目大意

有 $m$ 种金属，第 $i$ 种金属初始有 $g_i$ 克，且一克第 $i$ 种金属可以通过神秘配方变成一克第 $r_{i,1}$ 种金属和一克第 $r_{i,2}$ 种金属，问经过若干次反应（？）后最多会有多少克第 $1$ 种金属。

如果答案为 $\infin$，输出 `UNBOUNDED`；否则输出答案对 $10^9 + 7$ 取模后的结果。

（具体输出格式见题面）

# 解析

很容易想到考虑每种金属是否可能达到 $\infin$ 克。

~~没想到？那你可能不太适合做这种题……~~

为了方便：下文称一种金属是**无限的**，当且仅当这种金属可能达到 $\infin$ 克；若干种金属是**自无限的**，当且仅当这些金属在**不受除这些金属外的其他金属影响**的情况下是无限的；一种金属初始存在，当且仅当这种金属满足 $a_i \neq 0$。

首先我们要明确的一点是：如果第 $i$ 种金属是无限的，那么第 $r_{i,1}$ 种金属和第 $r_{i,2}$ 种金属也一定是无限的。这是题目告诉我们的，不解释。

由此我们很容易得出：**有双自环且初始存在的金属是无限的。**

（同时，我们的目标也从找到无限的金属，变成找到可以自无限的金属。）

众所周知，自环也是一种环，环属于一种强连通分量，而强连通分量的情况会比环的情况更全面，所以我们直接考虑一个强连通分量的情况。

当这个强连通分量只是一个单纯的环时，这些点（金属）之间的反应不会使得这些金属的总量变多（因为在只考虑环内部的情况下，这些金属的转化关系相当于一换一），但又因为这是一个环，所有金属之间可以互相转化，所以这些金属无法实现**自无限**。（需要注意的是，单自环的金属也属于这种情况。）

然而，当这个强连通分量中哪怕再多一条边时，情况就不一样了，因为此时这个强连通分量中存在一换二的关系，里面的金属总量会越换越多。

当然，你不能忽略这个强连通分量往外连的边。因为这些金属可以在自身总量不减少的同时让往外连的这些金属变多（如样例的第一组数据），所以**强连通分量缩点后连接的出边指向的强连通分量是无限的。**

所以，我们可以先找出所有的强连通分量，进行缩点的操作；然后对于每个**初始有金属存在的**强连通分量进行判断：

- 如果它不止一个点且不止一个环，那么它是**自无限的**。
- 如果它不止一个点但只有一个环，那么它的出边指向的强连通分量是**无限的**。
- 如果它只有一个点但是两条出边都是自环，那么它是**自无限的**。
- 如果它只有一个点但是有一条出边是自环，那么它的出边指向的强连通分量是**无限的**。
- 否则，它自身不是无限的，也不可能让出边指向的强连通分量无限。

处理完这些强连通分量后，不要忘了：

> 如果第 $i$ 种金属是无限的，那么第 $r_{i,1}$ 种金属和第 $r_{i,2}$ 种金属也一定是无限的。

所以处理完后，我们要再跑一次类似于拓扑排序的操作，将这些**无限的**点能走到的点都变成**无限的**。

处理完后，我们跑一遍真正的拓扑排序，处理**不是无限的**金属的答案即可。

**别忘了特殊考虑初始不存在的金属！**

# AC code

因为实现起来细节很多，所以贴个代码：

```cpp
#include <bits/stdc++.h>
#define N 200000
#define M 400000
#define K -10
#define INF 1145141919
#define mod 1000000007
#define int1 long long
using namespace std;
int1 n,i,j,a[N + 5];
int1 bs,hea[N + 5],nex[M + 5],to[M + 5];
int1 out[N + 5],Out[N + 5],in[N + 5];
vector<int1> suo[N + 5];//缩
int1 low[N + 5],dfn[N + 5],tot;
int1 cnt,p[N + 5],bel[N + 5],sum[N + 5];
int1 top,sta[N + 5];//栈和栈顶
bitset<N + 5> inf,send,nzero;
//send 是为了保证处理强连通分量时的时间复杂度
//nzero = not zero

//快读快写已省略

void add_edge(const int1 x,const int1 y){
	nex[++bs] = hea[x],hea[x] = bs,to[bs] = y;
	out[x]++;//原图的出度（其实放在本题就是 2）
	return ;
}
void Tarjan(const int1 x){
	dfn[x] = low[x] = ++tot;
	sta[++top] = x;
	for(int1 i = hea[x]; i; i = nex[i]){
		const int1 y = to[i];
		if(!dfn[y]){
			Tarjan(y);
			low[x] = min(low[x],low[y]);
		}else if(!bel[y]){
			low[x] = min(low[x],dfn[y]);
		}
	}
	if(low[x] == dfn[x]){
		cnt++;
		int1 now;
		do{
			now = sta[top--];
			bel[now] = cnt;//属于哪个强连通分量，缩点用的
			p[cnt]++;//点数
			sum[cnt] = (sum[cnt] + a[now]) % mod;//内部的和
			nzero[cnt] = nzero[cnt] | a[now];//以防猎奇数据出现 sum 取模后为 0 的情况
		}while(now != x);
	}
	return ;
}
void solve(const int1 id){
    n = read();
	for(i = 1; i <= n; i++){
		add_edge(i,read());
		add_edge(i,read());
	}
	for(i = 1; i <= n; i++){
		a[i] = read();
	}
	for(i = 1; i <= n; i++){
		if(!dfn[i]){
			Tarjan(i);
		}
	}
	for(i = 1; i <= n; i++){
		for(j = hea[i]; j; j = nex[j]){
			const int1 ii = to[j];
			if(bel[i] != bel[ii]){//缩点，重新建图
				Out[i]++;//统计新图的出度
				suo[bel[i]].emplace_back(bel[ii]);
				in[bel[ii]]++;
			}
		}
	}
	queue<int1> q;
	for(i = 1; i <= cnt; i++){
		if(!in[i]){
			q.push(i);
		}
	}
	while(!q.empty()){//拓扑排序，算答案
		const int1 now = q.front();
		q.pop();
		for(int1 nxt : suo[now]){
			sum[nxt] = (sum[nxt] + sum[now]) % mod;
			nzero[nxt] = nzero[nxt] | nzero[now];
			if(!(--in[nxt])){
				q.push(nxt);
			}
		}
	}
	for(i = 1; i <= n; i++){
		const int1 b = bel[i];
		if(p[b] == 1){
			if(out[i] - Out[i] == 1){//说明我有一个自环
				if(!send[b] && nzero[b]){
					send[b] = 1;
					for(int1 j : suo[b]){
						inf[j] = 1;
					}
				}
			}else if(!Out[i]){//说明我有两个自环
				inf[b] = 1;
			}
		}else{
			if(out[i] - Out[i] >= 2){//我在强连通分量内部至少有两条出边，说明里面不止一个环
				if(nzero[b]){
					inf[b] = 1;
				}
			}else{//（可能）只有一个环
				if(!send[b] && nzero[b]){
					send[b] = 1;
					for(int1 j : suo[b]){
						inf[j] = 1;
					}
				}
			}
		}
	}
	for(i = 1; i <= cnt; i++){
		if(inf[i]){
			q.push(i);
		}
	}
	while(!q.empty()){
		const int1 now = q.front();
		q.pop();
		for(int1 nxt : suo[now]){
			if(!inf[nxt]){
				inf[nxt] = 1;//全变无限
				q.push(nxt);
			}
		}
	}
	for(i = 1; i <= 1; i++){//（这里是为了方便调试才写成这个鬼样的）
		if(inf[bel[i]] && nzero[bel[i]]){//可能无限&我有金属
			//printf("Case #%lld: num #%lld: UNBOUNDED\n",id,i);
			printf("Case #%lld: UNBOUNDED\n",id);
		}else{
			// printf("Case #%lld: num #%lld: %lld\n",id,i,sum[bel[i]]);
			printf("Case #%lld: %lld\n",id,sum[bel[i]]);
		}
	}
	return ;
}
int main(){
	const int1 T = read();
	for(int1 sb = 1; sb <= T; sb++){
		solve(sb);
		//大量的多测清空
		bs = 0;
		for(i = 1; i <= n; i++){
			hea[i] = 0;
			bel[i] = dfn[i] = low[i] = 0;
			in[i] = Out[i] = out[i] = 0;
			a[i] = 0;
		}
		for(i = 1; i <= cnt; i++){
			sum[i] = 0;
			p[i] = 0;
			suo[i].clear();
		}
		send.reset(),inf.reset(),nzero.reset();
		top = 0;
		cnt = tot = 0;
	}
	return 0;
}
```

~~自认为讲得非常详细，所以给个赞吧 qaq~~
