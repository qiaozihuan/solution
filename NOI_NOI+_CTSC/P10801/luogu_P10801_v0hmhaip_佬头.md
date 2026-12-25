## Description
捷克海上的四方战舰将进行海战，规则如下：
- 战前，第 $i$ 艘战舰位于坐标 $(x_i, y_i)$ 处（两两不重合），其中 $x_i$ 和 $y_i$ 均为偶数，且隶属于北方、南方、东方或西方舰队之一。
- 海战分回合进行。每回合：
  - 各战舰同时按所属舰队要求移动：
    - 北方舰队：$y$ 坐标减 $1$；
    - 南方舰队：$y$ 坐标加 $1$；
    - 东方舰队：$x$ 坐标加 $1$；
    - 西方舰队：$x$ 坐标减 $1$。
  - 如果两艘或以上战舰占据同一格，它们将相撞沉没并立即消失。
- 当战舰不再发生碰撞时，海战结束。

请预知海战结束后幸存的战舰。
## Solution
- 大体思路：在战前求出每艘战舰可能被撞的最短时间。每次让时间最短的几对幸存的战舰消失，并更新幸存战舰可能被撞的最短时间，直到战舰都不可能相撞。

### 战前：求相撞时间
设某北方战舰位于 $(x_n,y_n)$，某南方战舰位于 $(x_s,y_s)$，某东方战舰位于 $(x_e,y_e)$，某西方战舰位于 $(x_w,y_w)$：
- 若西方战舰和东方战舰相撞。则有 $y_w=y_e,x_w\gt x_e$，在第 $\dfrac{x_w-x_e}{2}$ 个回合相撞。
- 若北方战舰和南方战舰相撞。则有 $x_n=x_s,y_n\gt y_s$，在第 $\dfrac{y_n-y_s}{2}$ 个回合相撞。
- 若北方战舰和东方战舰相撞。设 $(x_n,y_n-k)=(x_e+k,y_e),k\in \mathbb{N^+}$，由两点式可得 $y=x+(y_n-x_n)$ 或 $y=x+(y_e-x_e)$，则有 $y_n-x_n=y_e-x_e,x_n\gt x_e$，在第 $k$ 个回合相撞。
- 若西方战舰和北方战舰相撞。设 $(x_w-k,y_w)=(x_n,y_n-k),k\in \mathbb{N^+}$，由两点式可得 $y+x=y_w+x_w$ 或 $y+x=y_n+x_n$，则有 $y_w+x_w=y_n+x_n,x_w\gt x_n$，在第 $k$ 个回合相撞。
- 若南方战舰和东方战舰相撞。同理，有 $y_s+x_s=y_e+x_e,x_s\gt x_e$，在第 $x_s-x_e$ 个回合相撞。
- 若西方战舰和南方战舰相撞。同理，有 $y_w-x_w=y_s-x_s,x_w\gt x_s$，在第 $x_w-x_s$ 个回合相撞。

将每种相撞情况的两方战舰放在一起，按照相撞条件**排序**（满足**相等**条件的数据为**第一关键字**，另一数据为第二关键字）。
### 战时：战舰相撞
由于要不断更新相撞时间，考虑使用**优先队列**。

用 $lft_{i,j}$ 表示在第 $i$ 种情况下排序后位于 $j$ 的战舰**左侧第一艘**与之**同舰队**且**第一关键字相同**的战舰在排序后的位置，$rt_{i,j}$ 表示在第 $i$ 种情况下排序后位于 $j$ 的战舰**右侧第一艘**与之**同舰队**且**第一关键字相同**的战舰在排序后的位置，那么在第 $i$ 种情况下排序后位于 $x,y~(x\lt y)$ 的两艘战舰的相撞时间需要更新，则可以通过 $x\gets lft_{i,x}$ 或 $y\gets rt_{i,y}$。

为了避免不必要的更新，初始时可以只把排序后**相邻**的两艘战舰的相撞时间加入队列（显然同舰队的战舰不会相撞）。在更新的时候还可以进行**路径压缩**。代码时间复杂度 $\mathcal O(N\log N)$。
## Code
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <queue>
#define se second
#define fi first
using namespace std;
const int N = 200005;
int n, x[N], y[N], xk[]={0,1,-1,1,1,-1}, yk[]={1,0,1,1,1,1}, _, lft[6][N], rt[6][N];
vector <int> a[6], b; //0:WE,1:NS,2:NE,3:WN,4:SE,5:WS
char team[N], t[] = "ESENES";
bool ruin[N], tadd;
int read(){
	int x = 0;
	char a = getchar();
	while(a < '0' || '9' < a) a = getchar();
	while('0' <= a && a <= '9') x = (x << 1) + (x << 3) + (a ^ 48), a = getchar();
	return x;
}
void write(int x){
	if(x > 9) write(x / 10);
	putchar(x % 10 | 48);
}
bool cmp(int &a, int &b){
	if(xk[_]*x[a] + yk[_]*y[a] == xk[_]*x[b] + yk[_]*y[b]) return yk[_] == 0? y[a] < y[b]: x[a] < x[b];
	return xk[_]*x[a] + yk[_]*y[a] < xk[_]*x[b] + yk[_]*y[b];
}
int dis(int &a, int &b){
	if(x[a] == x[b]) return y[b] - y[a] >> 1;
	if(y[a] == y[b]) return x[b] - x[a] >> 1;
	return x[b] - x[a];
}
struct cmp1{
	bool operator()(pair <int, int> &a, pair <int, int> &b){
		return dis(a.fi, a.se) > dis(b.fi, b.se);
	}
};
priority_queue <pair <int, int>, vector <pair <int, int>>, cmp1> d; //<id1,id2>
int lfind(int &x){
	if(ruin[x]) return x = lft[_][x]? lfind(lft[_][x]): 0;
	return x;
}
int rfind(int &x){
	if(ruin[x]) return x = rt[_][x]? rfind(rt[_][x]): 0;
	return x;
}
void add(pair <int, int> &k){
	if(y[k.fi] == y[k.se]) _ = 0;
	else if(x[k.fi] == x[k.se]) _ = 1;
	else if(team[k.se] == 'N') _ = 2;
	else if(team[k.fi] == 'N') _ = 3;
	else if(team[k.fi] == 'E') _ = 4;
	else _ = 5;
	if(tadd) k.fi = lft[_][k.fi], k.se = rt[_][k.se];
	if(lfind(k.fi) && rfind(k.se)) d.push(k);
}
int main(){
	n = read();
	for(int i = 1; i <= n; ++ i){
		x[i] = read(), y[i] = read(), team[i] = getchar();
		if(team[i] == 'N') a[1].push_back(i), a[2].push_back(i), a[3].push_back(i);
		else if(team[i] == 'S') a[1].push_back(i), a[4].push_back(i), a[5].push_back(i);
		else if(team[i] == 'E') a[0].push_back(i), a[2].push_back(i), a[4].push_back(i);
		else a[0].push_back(i), a[3].push_back(i), a[5].push_back(i);
	}
	for(_ = 0; _ <= 5; ++ _){
		sort(a[_].begin(), a[_].end(), cmp);
		for(int i = 0, j; i < a[_].size(); i = j){
			j = i + 1;
			while(j < a[_].size() && xk[_]*x[a[_][j]] + yk[_]*y[a[_][j]] == xk[_]*x[a[_][i]] + yk[_]*y[a[_][i]]) ++ j;
			if(i + 1 == j) continue;
			int p = -1, back = 0;
			for(int k = i; k < j; ++ k)
				if(team[a[_][k]] == t[_]){
					if(p != -1) lft[_][a[_][k]] = a[_][p];
					p = k, back = a[_][k];
				}
				else if(back && team[a[_][k - 1]] == t[_]){
					lft[_][a[_][k]] = a[_][p];
					d.push(make_pair(back, a[_][k]));
				}
			p = -1;
			for(int k = j - 1; k >= i; k --)
				if(team[a[_][k]] != t[_]){
					if(p != -1) rt[_][a[_][k]] = a[_][p];
					p = k;
				}
				else if(p != -1) p = -1;
		}
	}
	while(!d.empty()){
		pair <int, int> i = d.top();
		d.pop();
		while(ruin[i.fi] || ruin[i.se]){
			tadd = 0, add(i);
			if(d.empty()) break;
			i = d.top(), d.pop();
		}
		if(!i.fi || !i.se) break;
		if(!d.empty()){
			pair <int, int> j = d.top();
			while(dis(i.fi, i.se) == dis(j.fi, j.se)){
				if(!ruin[j.se] && !ruin[j.fi]) b.push_back(j.fi), b.push_back(j.se), tadd = 1;
				else tadd = 0;
				add(j), d.pop();
				if(d.empty()) break;
				j = d.top();
			}
		}
		b.push_back(i.fi), b.push_back(i.se), tadd = 1, add(i);
		for(int i: b) ruin[i] = 1;
		b.clear();
	}
	for(int i = 1; i <= n; ++ i) if(!ruin[i]) write(i), putchar('\n');
	return 0;
}
```
