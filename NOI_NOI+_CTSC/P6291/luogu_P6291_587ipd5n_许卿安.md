堪比大模拟的构造，战斗爽！

注意到 $5\mid n$，这启发我们将该 $n\times n$ 的棋盘分割为 $\dfrac n5\times\dfrac n5$ 个 $5\times5$ 的小块，每小块独立求解，再把它们拼起来。

先看大块，如何保证不重不漏，最后回到左上角？

$\dfrac n5$ 为偶数的情况，我们可以通过以下路径达到：

![](https://cdn.luogu.com.cn/upload/image_hosting/20c5lcoi.png)

$\dfrac n5$ 为奇数时，通过染色等方式容易证明不能只通过上下左右移动达成目标，我们需要至少斜着移动一次：

![](https://cdn.luogu.com.cn/upload/image_hosting/ezpllfzs.png)

那么大块内应该如何构造呢？接下来我们根据 $m=\dfrac n5$ 的奇偶性分类讨论。

下文中大块 $(x,y)$（$1\le x,y\le\dfrac n5$）表示第 $x$ 行第 $y$ 个大块，格子 $(i,j)$（$1\le i,j\le5$）表示某个大块中第 $i$ 行第 $j$ 个格子。

:::info[已知起、终点，在 $5\times5$ 大块内暴搜的代码]

```cpp
void dfs(int x,int y,int edx,int edy,int st){
	if(ok) return ;
	if(st==25){
		if(x==edx && y==edy){
			for(int i=1; i<=5; i++)
				for(int j=1; j<=5; j++) b[i][j][cn]=c[i][j];
			ok=1;
		}
		return ;
	}
	c[x][y]=st;
	if(x<=2 && !c[x+3][y]) dfs(x+3,y,edx,edy,st+1);
	if(x>=4 && !c[x-3][y]) dfs(x-3,y,edx,edy,st+1);
	if(y<=2 && !c[x][y+3]) dfs(x,y+3,edx,edy,st+1);
	if(y>=4 && !c[x][y-3]) dfs(x,y-3,edx,edy,st+1);
	if(x<=3 && y<=3 && !c[x+2][y+2]) dfs(x+2,y+2,edx,edy,st+1);
	if(x<=3 && y>=3 && !c[x+2][y-2]) dfs(x+2,y-2,edx,edy,st+1);
	if(x>=3 && y<=3 && !c[x-2][y+2]) dfs(x-2,y+2,edx,edy,st+1);
	if(x>=3 && y>=3 && !c[x-2][y-2]) dfs(x-2,y-2,edx,edy,st+1);
	c[x][y]=0;
}
void get5(int sx,int sy,int ex,int ey){
	for(int i=1; i<=5; i++)
		for(int j=1; j<=5; j++) c[i][j]=0;
	ok=0;
	dfs(sx,sy,ex,ey,1);
	b[ex][ey][cn]=25;
}
```

:::

下文中，某大块至某大块均指的是上面的图中的路径。

### $m$ 为偶数

#### 大块 $(1,1)$

对于第一个大块，我们需要留出最后从右侧进来的路，我保留的是 $(1,4)$ 这个格子；还要保证终点能直接进入下面的大块。暴搜即可。

实现方面，我们直接将暴搜终点格子为 $(1,4)$，最后将该格子的序号设为 $n^2$。


:::success[构造示例]{open}

其中 $0$ 表示 $n^2$。
```
 1 20 17  0 12
 9  4 14 22  7
18 24 11 19 16
 2 21  8  3 13
10  5 15 23  6
```
:::

#### 大块 $(2,1)$ 至 $(m-1,1)$

由上面的构造，从大块 $(1,1)$ 出发，会从大块 $(2,1)$ 的格子 $(1,2)$ 进入该大块。

为了方便我们令这一列除 $(2,1)$ 外的所有大块起点均为格子 $(1,1)$。则终点均为格子 $(3,1)$。暴搜即可。

:::success[$(2,1)$ 构造示例]{open}
```
 9  1 15  8 20
 4 12 18  3 13
25  7 21 24 16
10  2 14 11 19
 5 23 17  6 22
```
:::
:::success[其余大块构造示例]{open}
```
 1 17 24  4 10
22 14  8 19 13
25  5 11 16  6
 2 18 23  3  9
21 15  7 20 12
```

:::

#### 大块 $(m,1)$ 至 $(m,m-1)$

这里我们要向右移动，因此终点要变为格子 $(1,3)$。
:::success[构造示例]{open}
```
 1 22 25  4 10
17 14  8 20 15
24  5 11 23  6
 2 21 16  3  9
18 13  7 19 12
```
:::

#### 大块 $(m,m)$

这里我们要向上移动，因此终点要变为格子 $(3,1)$。

:::success[构造示例]{open}
```
 1 17 24  4 10
22 14  8 19 13
25  5 11 16  6
 2 18 23  3  9
21 15  7 20 12
```
:::

#### 大块 $(m-1,m)$

起点为格子 $(5,1)$，下个大块在左边。因此从 $(5,1)$ 到 $(1,3)$。

:::success[构造示例]{open}
```
14 19 25 13 20
 2 11 16  3 23
 8  5 21  9  6
15 18 24 12 17
 1 10  7  4 22
```
:::

#### 大块 $(m-1,m-1)$ 至 $(m-1,3)$

起点为格子 $(1,5)$，下个大块在左边。因此从 $(1,5)$ 到 $(1,3)$。

:::success[构造示例]{open}
```
10  4 25 22  1
15 20  8 14 17
 6 23 11  5 24
 9  3 16 21  2
12 19  7 13 18
```
:::

#### 大块 $(m-1,2)$

起点为格子 $(1,5)$，下个大块在上边。因此从 $(1,5)$ 到 $(3,1)$。

:::success[构造示例]{open}
```
10  4 24  9  1
18  7 12 17 22
25 15 20  5 14
11  3 23  8  2
19  6 13 16 21
```
:::

#### 大块 $(m-2,2)$

起点为格子 $(5,1)$，下个大块在右边。因此从 $(5,1)$ 到 $(1,3)$。

:::success[构造示例]{open}
```
14 19 25 13 20
 2 11 16  3 23
 8  5 21  9  6
15 18 24 12 17
 1 10  7  4 22
```
:::

#### 大块 $(m-2,3)$ 至 $(1,3)$

不断重复最后两行的构造即可。

#### 大块 $(1,2)$

起点为格子 $(1,5)$，终点可以一步走进大块 $(1,1)$ 中的格子 $(1,4)$。因此从 $(1,5)$ 到 $(1,2)$。

注意 $n=10$ 时，起点为格子 $(5,1)$。

:::success[构造示例]{open}
```
12 25 17 20  1
 7 22 14  4  9
16 19 11 24 18
13  3  8 21  2
 6 23 15  5 10
```
:::

:::success[构造示例（$n=10$）]{open}
```
10 25 17 11 22
 2 13  8  3 19
16  5 21 15  6
 9 24 18 12 23
 1 14  7  4 20
```
:::

### $m$ 为奇数

#### 大块 $(1,1)$

最后要从大块 $(2,2)$ 进入，考虑留出格子 $(3,3)$ 和 $(5,5)$。

这里我直接暴力找的终点为格子 $(3,3)$ 且倒数第二个格子为 $(5,5)$ 的路径。

:::success[构造示例]{open}
```
1 21 6 9 20
14 11 3 17 12
5 8 0 22 7
2 18 13 10 19
15 23 4 16 0
```
:::

### 大块 $(2,1)$ 至 $(3,m)$

由图可知，这种情况一直到回到第二行大块以前都和偶数的情况一样。

#### 大块 $(2,m)$

这里得往上走。

起点在格子 $(5,1)$。因此从 $(5,1)$ 到 $(3,1)$。

:::success[构造示例]{open}
```
10 16 24 11 19
 2 13  8  3 22
25  5 20 15  6
 9 17 23 12 18
 1 14  7  4 21
```
:::

#### 大块 $(1,m)$

起点在 $(5,1)$，下个大块在左边。因此从 $(5,1)$ 到 $(5,3)$。

:::success[构造示例]{open}
```
18 13  7 19 12
 2 21 16  3  9
24  5 11 23  6
17 14  8 20 15
 1 22 25  4 10
```
:::

#### 大块 $(1,m-1)$

起点在 $(5,5)$，下个大块在下面。因此从 $(5,5)$ 到 $(3,5)$。

:::success[构造示例]{open}
```
19 11 24 16 10
22  3  8 13  2
 6 15 20  5 25
18 12 23 17  9
21  4  7 14  1
```
:::

#### 大块 $(2,m-1)$

起点在 $(1,5)$，下个大块在左边。因此从 $(1,5)$ 到 $(5,3)$。

:::success[构造示例]{open}
```
22  4  7 10  1
17 12 24 18 15
 6  9 21  5  8
23  3 16 11  2
20 13 25 19 14
```
:::

#### 大块 $(2,m-2)$

起点在 $(5,5)$，下个大块在上面。因此从 $(5,5)$ 到 $(3,5)$。

:::success[构造示例]{open}
```
19 11 24 16 10
22  3  8 13  2
 6 15 20  5 25
18 12 23 17  9
21  4  7 14  1
```
:::

### 大块 $(1,m-2)$ 至 $(1,2)$

不断重复右边两列的构造即可。

### 大块 $(2,2)$

起点为 $(1,5)$，终点要能一步进入大块 $(1,1)$ 的格子 $(5,5)$。因此从 $(1,5)$ 到 $(2,2)$。

:::success[构造示例]{open}
```
12  4 20 11  1
15 25  8 16 22
 6 18 13  5 19
 9  3 21 10  2
14 24  7 17 23
```
:::

完结撒花。

:::success[完整代码]

前排提示：写的一坨屎山，但我懒得改了，仅供参考/kk

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

const int N=1e3+2;
int n;
int ans[N][N];
int b[6][6][202];
int c[6][6];
bool ok=0;
int cn;

void dfs(int x,int y,int edx,int edy,int st){
	if(ok) return ;
	if(st==25){
		if(x==edx && y==edy){
			for(int i=1; i<=5; i++)
				for(int j=1; j<=5; j++) b[i][j][cn]=c[i][j];
			ok=1;
		}
		return ;
	}
	c[x][y]=st;
	if(x<=2 && !c[x+3][y]) dfs(x+3,y,edx,edy,st+1);
	if(x>=4 && !c[x-3][y]) dfs(x-3,y,edx,edy,st+1);
	if(y<=2 && !c[x][y+3]) dfs(x,y+3,edx,edy,st+1);
	if(y>=4 && !c[x][y-3]) dfs(x,y-3,edx,edy,st+1);
	if(x<=3 && y<=3 && !c[x+2][y+2]) dfs(x+2,y+2,edx,edy,st+1);
	if(x<=3 && y>=3 && !c[x+2][y-2]) dfs(x+2,y-2,edx,edy,st+1);
	if(x>=3 && y<=3 && !c[x-2][y+2]) dfs(x-2,y+2,edx,edy,st+1);
	if(x>=3 && y>=3 && !c[x-2][y-2]) dfs(x-2,y-2,edx,edy,st+1);
	c[x][y]=0;
}
void get5(int sx,int sy,int ex,int ey){
	for(int i=1; i<=5; i++)
		for(int j=1; j<=5; j++) c[i][j]=0;
	ok=0;
	dfs(sx,sy,ex,ey,1);
	b[ex][ey][cn]=25;
}
void init(){
	get5(1,1,3,1);cn++;//0down/up1
    get5(1,1,1,3);cn++;//1right
    get5(1,5,1,3);cn++;//2left
    get5(5,1,1,3);cn++;//3left1/right1
    get5(1,5,3,1);cn++;//4up2
    get5(1,2,3,1);cn++;//5down1
    
    get5(5,1,3,1);cn++;//6up3
    get5(5,1,5,3);cn++;//7left3
    get5(5,5,3,5);cn++;//8down3
    get5(1,5,5,3);cn++;//9left4
    get5(5,5,3,1);cn++;//10up4
    get5(3,2,3,1);cn++;//11down2
}

int cnt;

void work(int x,int y,int cn){
	for(int i=x,i1=1; i<=x+4; i++,i1++) for(int j=y,j1=1; j<=y+4; j++,j1++) ans[i][j]=b[i1][j1][cn]+cnt;
	cnt+=25;
}
void fd1(){
	get5(1,1,1,4);
	for(int i=1; i<=5; i++) for(int j=1; j<=5; j++) ans[i][j]=b[i][j][cn];
	ans[1][4]=n*n;
	cnt+=24;cn++;
}
void left1(){
	if(n==10) get5(5,1,1,2);
	else get5(1,5,1,2);
	for(int i=1; i<=5; i++) for(int j=1; j<=5; j++) ans[i][j+5]=b[i][j][cn]+cnt;
}

void dfs2(int x,int y,int st){
	if(ok || (st==24 && !(x==5 && y==5)) || (st==23 && x<=2)) return ;
	if(st==25){
		if(x==3 && y==3){
			for(int i=1; i<=5; i++)
				for(int j=1; j<=5; j++) ans[i][j]=c[i][j];
			ans[3][3]=n*n;ans[5][5]=n*n-1;
			ok=1;cnt+=23;
		}
		return ;
	}
	c[x][y]=st;
	if(x<=2 && !c[x+3][y]) dfs2(x+3,y,st+1);
	if(x>=4 && !c[x-3][y]) dfs2(x-3,y,st+1);
	if(y<=2 && !c[x][y+3]) dfs2(x,y+3,st+1);
	if(y>=4 && !c[x][y-3]) dfs2(x,y-3,st+1);
	if(x<=3 && y<=3 && !c[x+2][y+2]) dfs2(x+2,y+2,st+1);
	if(x<=3 && y>=3 && !c[x+2][y-2]) dfs2(x+2,y-2,st+1);
	if(x>=3 && y<=3 && !c[x-2][y+2]) dfs2(x-2,y+2,st+1);
	if(x>=3 && y>=3 && !c[x-2][y-2]) dfs2(x-2,y-2,st+1);
	c[x][y]=0;
}
void fd2(){
	for(int i=1; i<=5; i++)
		for(int j=1; j<=5; j++) c[i][j]=0;
	ok=0;
	dfs2(1,1,1);
}
void lu(){
	get5(1,5,2,2);
	for(int i=1; i<=5; i++) for(int j=1; j<=5; j++) ans[i+5][j+5]=b[i][j][cn]+cnt;
}

#define down(x,y) work(x,y,0)
#define right(x,y) work(x,y,1)
#define left(x,y) work(x,y,2)
#define tr(x,y) work(x,y,3)
#define up1(x,y) work(x,y,0)
#define up2(x,y) work(x,y,4)
#define down1(x,y) work(x,y,5)
#define up3(x,y) work(x,y,6)
#define left3(x,y) work(x,y,7)
#define down3(x,y) work(x,y,8)
#define left4(x,y) work(x,y,9)
#define up4(x,y) work(x,y,10)
#define down2(x,y) work(x,y,11)

int main(){
    cin>>n;init();int m=n/5;
	if(m%2==0){
		fd1();
		for(int i=6; i<n-4; i+=5){
			if(i==6) down1(i,1);
			else down(i,1);
		} 
		right(n-4,1);
		for(int i=n-4; i>=1; i-=5){
			for(int j=6; j<n-4; j+=5){
                if(i!=n-4 && j==6) tr(i,6);
				else right(i,j);
			} 
			up1(i,n-4);
			i-=5;
			for(int j=n-4; j>6; j-=5){
				if(j==n-4) tr(i,n-4);
				else left(i,j);
			} 
			if(i>1) up2(i,6);
			else left1();
		}
	}
	else{
		fd2();
		for(int i=6; i<=n-4; i+=5){
			if(i==6) down2(i,1);
			else if(i==n-4) right(i,1);
			else down(i,1);
		} 
		for(int i=n-4; i>=11; i-=5){
			for(int j=6; j<n-4; j+=5){
                if(i!=n-4 && j==6) tr(i,6);
				else right(i,j);
			} 
			up1(i,n-4);
			i-=5;
			if(i==6) break;
			for(int j=n-4; j>6; j-=5){
				if(j==n-4) tr(i,n-4);
				else left(i,j);
			} 
			up2(i,6);
		}
		for(int j=n-4; j>=11; j-=5){
			if(j==n-4) up3(6,j);
			else up4(6,j);
			left3(1,j);
			j-=5;
			down3(1,j);
			if(j==6) lu();
			else left4(6,j);
		}
	}
	for(int i=1; i<=n; i++) for(int j=1; j<=n; j++) cout<<ans[i][j]<<" \n"[j==n];
	return 0;
}
```
:::
