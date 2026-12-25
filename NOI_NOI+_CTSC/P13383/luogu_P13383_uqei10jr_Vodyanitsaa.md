可爱的矩阵群老师 @[MatrixGroup](https://www.luogu.com.cn/user/483824) 把这道题放到了我们模拟赛的 T4，怎么这么困难。赛后听会了来写个题解。

据矩阵群说 std 好像是 $\Theta(nm\log^4(nm))$ 的，但是矩阵群加强了数据，并且神奇地把它优化到了 $\Theta(nm\log(nm))$。

机房同学似乎用 AI 把它爆了，爆出了 $\Theta(nm)$ 的做法，真的假的。

矩阵群：意料之中。

下面介绍 $\Theta(nm\log(nm))$ 的做法。

## solution

### 思路

记当前正在讨论的点为 $u$，其坐标为 $(i,j)$，所有与其相邻的格子为 $v$，初始的高度为 $a_{i,j}$，最终的水位高度为 $p_{i,j}$，答案数组为 $c_{i,j}$。

转化一下答案，要求的全部被侵蚀为 $0$ 的天数也是水位全部降为 $0$ 的天数。

显然，一个格子**至少**要 $h_{i,j} = \lceil \dfrac{a_{i,j}}{M} \rceil$ 天才能归零，因为每天最多侵蚀 $M$ 的高度，注意不是严格等于。边界上的点的答案就是这个，因为边界上的点都接着一个高度为 $0$ 的边界外的点，可以直接往边界外流。

那么对于不是边界的点，我们分两种情况讨论。

对于 $a_{i,j} = 0$ 的点，那么只要周围的任意一个点水位归零，那么它的水位也会归零，要不然就会被周围堵着降不下去。所以 $c_u = \min c_v$。

对于 $a_{i,j} \ne 0$ 的点，它首先要等它周围的点 $u$ 水位归零，然后在第二天它的高度才能被侵蚀为 $0$，水位也会降成 $0$。即 $c_u = \max(h_u,\min c_v+1)$。那它是不是答案的上界呢？实际上是的，证明在后面给出。

:::info[证明]
证明参考矩阵群的证法，其实我也不知道是如何想到的，但是肯定有需要这个的同学。

证明这个时间是上界，即证明在 $c_u$ 这一天，这一格的水位已经归零，即证明 $c_u \ge \max(h_u,c_v+1)$。分两种情况考虑。记 $i$ 天后格子 $u$ 的高度为 $A_u(i)$，水位高度为 $P_u(i)$。

- 若 $h_u\ge c_v+1$，因为每天高度至多下降 $M$，所以水位也至多下降 $M$。而 $P_v(c_v) = 0$，所以 $P_v(c_v-k)\ge k\times M$。又因为 $h_u > c_v+1$，故 $A_u(0)>(c_v+1)\times M$，$A_u(i)>(c_v+1-i)\times M\ge P_v(i)+M$。因此 $A_u(i)$ 在 $c_v$ 天前每天都会减少 $M$，而之后又因为邻居水位是 $0$ 而每天减少 $M$，所以 $c_u = h_u$。

- 若 $h_u\le c_v+1$，则 $A_u(0) \le (c_v+1) \times M$。可以归纳证明 $i \le c_v$ 时 $A_u(i) \le (c_v+1-i)\times M$。这是因为有 $i\le c_v$ 时有 $P_v(i)\le (c_v-i)\times M$，而 $A_u(i+1)$ 一定不大于 $\max(A_u(i)-M,P_v(i))\le (c_v-i)\times M$，因此归纳成立。
:::

接着考虑推出一般的递推式。不难想象如果有一个高度为 $0$ 的连通块，水位处处相等，并且如果它周边有一个口子漏了，那么它里面所有的水就都能流出去。

那么可以得出递推式：

- 若 $a_u = 0$，$c_u = \min c_v$。

- 若 $a_u \ne 0$，$c_u = \min(h_u,c_v+1)$

这是因为对于任意一个 $a_u=0$ 的 $u$，它的水一定在周围某个 $a_v\ne0$ 的格子被侵蚀到 $0$ 之后才能流光。而如果 $a_u \ne 0$，周围一定有一个点 $v$ 使得 $c_v<c_u$，实在大不了就流到边界外。

其实现在就分讨也可以，只不过因为神秘原因我的分讨没有过。所以我们把它归纳成一条递推式：

$$
c_u \gets \min(c_u,\max(\lceil \dfrac{a_{u}}{M} \rceil,c_v+[a_u>0]))
$$

其中 $[a_v>0]$ 是带艾佛森括号的表达式，相当于 C++ 中的 `a[v]>0`，即结果为真表达式为 $1$，结果为假表达式为 $0$。

### 实现

观察递推式不难发现，这个式子很像松弛操作，于是我们在网格上写一个 Dijkstra 的变种即可。具体的，以边界格子为源，将它们单独处理，并压入队列，接着从边界格子向内扩展即可。

## code

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define pii pair<int,int>
#define debug(x) cerr<<"debug "<<__LINE__<<":"<<#x<<" = "<<x<<"\n"
#define For(i,a,b) for(int i = a;i<=b;i++)
#define Rof(i,a,b) for(int i = a;i>=b;i--)
inline __int128 read(){__int128 x=0,f=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-'){f=-1;}c=getchar();}while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}return f*x;}
inline void write(__int128 x){if(x<0){putchar('-');x=-x;}if(x>9)write(x/10);putchar(x%10+'0');}
using namespace std;
int a[25][25],n,m,w;
int dis[25][25];
bool vis[25][25];
struct node{
	int dis,x,y;
	bool operator>(const node &a) const{return dis>a.dis;}
};

int X[] = {1,-1,0,0};
int Y[] = {0,0,1,-1};
bool check(int x,int y){
	if(x<1||x>n||y<1||y>m) return 0;
	return 1;
}
int h(int x,int y){
	return (a[x][y]+w-1)/w;
}
priority_queue<node,vector<node>,greater<node>> q;
void dijkstra(){
	memset(vis,0,sizeof(vis));
	For(i,1,n){
		For(j,1,m){
			dis[i][j] = LLONG_MAX;
		}
	}
	For(i,1,n){
		dis[i][1] = h(i,1);
		dis[i][m] = h(i,m);
		q.push({dis[i][1],i,1});
		q.push({dis[i][m],i,m});
	}
	For(i,1,m){
		dis[1][i] = h(1,i);
		dis[n][i] = h(n,i);
		q.push({dis[1][i],1,i});
		q.push({dis[n][i],n,i});
	}
	while(!q.empty()){
		int x = q.top().x,y = q.top().y;
		q.pop();
		if(vis[x][y]) continue;
		vis[x][y] = 1;
		For(i,0,3){
			int dx = x+X[i],dy = y+Y[i];
			if(check(dx,dy)){
				dis[dx][dy] = min(dis[dx][dy],max(h(dx,dy),dis[x][y]+(a[dx][dy]>0)));
				q.push({dis[dx][dy],dx,dy});
			}
		}
	}
}
void solve(int id){
	n = read();
	m = read();
	w = read();
	For(i,1,n){
		For(j,1,m) a[i][j] = read();
	}
	dijkstra();
	int ans = -1;
	For(i,1,n){
		For(j,1,m){
			ans = max(ans,dis[i][j]);
		}
	}
	printf("Case #%d: %lld\n",id,ans);
}
signed main(){
	int t = read();
	For(i,1,t){
		solve(i);
	}
	return 0;
}

//「传说中，水妖的歌声能引诱水手沉沦。但要是所有人都跳进水里了，这个消息又是谁带回来的呢？」

//「可能是矮灵吧，因为矮灵水手就算听到歌声，也翻不过船边的围栏…开玩笑的，不要瞪我啦，奥黛塔！」
```

## 注意

- 记得开 `long long`，并且此时原本给最短路赋的最大值 `0x3f3f3f3f` 不够用，可以改成 `LLONG_MAX`。

- 多测清空。

- 别像我一样饭堂把 `%lld` 写成 `%d`，可以试试开 `-Wall`。

![](https://cdn.luogu.com.cn/upload/image_hosting/54y03fbp.webp)

## 结语

本篇题解**参考**了矩阵群老师 @[MatrixGroup](https://www.luogu.com.cn/user/483824) 的解法，希望矩阵群不要在意。谢谢矩阵群喵！矩阵群老师可爱喵！
