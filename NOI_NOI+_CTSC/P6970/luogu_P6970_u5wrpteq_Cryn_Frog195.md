# 题意
给定 $n$ 个点 $m$ 条边的有向图，`Gennady` 和 `Georgiy` 两个玩家玩棋子移动游戏，若一个玩家无法操作则输。两个玩家都希望赢，相比之下，`Gennady` 更希望无限循环，而 `Georgiy` 更希望游戏次数有限，问不同的玩家先后和棋子起点下的结果。
# 转化
我们发现分析这三种情况比较困难，相比之下，对于数大小的博弈则更好做，加上次数有限的结果比无限的结果更好处理，我们加入一个人，也就是老板 `Otter`，他会干下列的事情：

1. 如果 `Georgiy` 赢了， `Otter` 会奖励他 $2$ 年长假。
2. 如果 `Georgiy` 输了， `Otter` 因特殊原因会给他 $1$ 年长假。
3. 如果游戏无限循环，`Otter` 啥都做不了，不会给假期。

这样就变成了：

- `Georgiy` 希望获得更长的假期；
- `Gennady` 希望 `Georgiy` 的假期尽可能短。

接下来就方便操作了。
# 博弈

我们先确定 `Georgiy` 有 $2$ 年假期的情况，再确定 $1$ 年假期的情况，余下的就是没假期的情况。

对于没有出度的点：

- 如果此时轮到 `Gennady`，那么他输了，`Georgiy` 将有 $2$ 年假期；
- 轮到 `Georgiy`，那么他会有 $1$ 年假期。

我们从一个确定的情况反推，也就是对于一个点的状态通过入边到上一个点对应的状态，得到：

- 如果在上一个点时轮到 `Georgiy`，走到这个点对他来说最好，他会直接选择这个点。
- 但如果是轮到 `Gennady`，走到这个点对他最不利，那么除非他无路可走，否则一定不走这个点。

我们用用队列存储以确定但没有进行往回推的状态，每次取出队首通过回边扩展，用数组 $c_i$ 记录轮到 `Gennady` 时还有几种选择，就可以 $\operatorname{O}(n + m)$ 的解决这个问题了。

# 代码


```cpp
/*
Change status to value
Value =2 when Georgiy win,=1 when Gennady wins,=0 when draw
Then we can say that Georgiy wants the maxinum score,while Gennady wants the mininum.
These makes the problem easier.
*/
#include<cstdio>
#include<vector>
#include<queue>
using namespace std;
int n,m,a,b;
vector<int>e[100009];
int d[100009],pd[100009],dp[100009][2];//0 for Gennady,1 for the other
bool vis[100009][2];
char p[2][3] = {{'D','W','L'},{'D','L','W'}};
queue<int>qx,qy;
int main(){
	scanf("%d %d",&n,&m);
	for(int i = 1; i <= m; i ++){
		scanf("%d %d",&a,&b);
		d[a] ++;
		e[b].push_back(a);
		pd[a] ++;
	}
	//status 2
	for(int i = 1; i <= n; i ++){
		if(pd[i] == 0){
			dp[i][0] = 2;
			qx.push(i);
			qy.push(0);
		}
	}
	while(!qx.empty()){
		int dx = qx.front(),dy = qy.front();
		qx.pop(),qy.pop();
		if(vis[dx][dy])
			continue;
		vis[dx][dy] = true;
		for(int i = 0; i < e[dx].size(); i ++){
			int tx = e[dx][i],ty = dy ^ 1;
			if(ty == 1){
				if(dp[tx][1] < 2){
					dp[tx][1] = 2;
					qx.push(tx),qy.push(ty);
				}
			}
			else{
				d[tx] --;
				if(d[tx] == 0){//have to choose this
					dp[tx][0] = 2;
					qx.push(tx),qy.push(ty);
				}
			}
		}
	}
	//status 1
	for(int i = 1; i <= n; i ++){
		if(pd[i] == 0){
			dp[i][1] = 1;
			qx.push(i);
			qy.push(1);
		}
	}
	while(!qx.empty()){
		int dx = qx.front(),dy = qy.front();
		qx.pop(),qy.pop();
		if(vis[dx][dy])
			continue;
		vis[dx][dy] = true;
		for(int i = 0; i < e[dx].size(); i ++){
			int tx = e[dx][i],ty = dy ^ 1;
			if(ty == 1){
				if(dp[tx][1] < 1){
					dp[tx][1] = 1;
					qx.push(tx),qy.push(ty);
				}
			}
			else{
				d[tx] --;
				if(d[tx] == 0){//have to choose this
					dp[tx][0] = 1;
					qx.push(tx),qy.push(ty);
				}
			}
		}
	}
	//All the status couldn't update is 0
	for(int i = 1; i <= n; i ++)
		putchar(p[0][dp[i][0]]);
	puts("");
	for(int i = 1; i <= n; i ++)
		putchar(p[1][dp[i][1]]);
	puts("");
}
```
