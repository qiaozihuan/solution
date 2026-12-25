这里给出 [suibian1234](https://www.luogu.com.cn/user/329682) 大佬的做法。

## 思路
我们先考虑下横着连下两颗棋 $(x,y),\ (x+1,y)$（`x` 为人，`o` 为绝顶聪明交互库，`.` 为空棋格）：

```
xx
..
```

接下来分类讨论：

1. 交互库弱智，没下 $(x,y\pm 1),\ (x+1,y\mp 1)$，则直接下 $(x,y\pm 1),\ (x,y\pm 1)$ 取得胜利。
2. 交互库正常，下了 $(x,y\pm 1),\ (x+1,y\mp 1)$，由于四种情况其实都是对称的，这里只讨论下了 $(x,y-1),\ (x+1,y+1)$ 的情况（代码里四种情况都得讨论）：

```
o.
xx
.o
```

那么我们就再向右上方斜着走两步，即下 $(x+2,y-1),\ (x+3,y-2)$，此时棋盘状况为：

```
...x
o.x.
xx..
.o..
```

考虑交互库，它有 $5$ 种下法：

1. 交互库弱智，没有下 $(x+1,y-1),\ (x+2,y-2)$ 或 $(x+1,y-1),\ (x+3,y-1)$ 或 $(x+2,y),\ (x+2,y-2)$ 或 $(x+2,y),\ (x+3,y-1)$ 四种情况的一种，直接通过下 $(x+1,y-1),\ (x+2,y)$ 或 $(x+3,y-1),\ (x+2,y-2)$ 取得胜利。
2. 交互库下 $(x+2,y),\ (x+2,y-2)$，即

```
..ox
o.x.
xxo.
.o..
```

此时我们下 $(x-1,y),\ (x+4,y-2)$，即

```
...oxx
.o.x..
xxxo..
..o...
```

此时若它用一颗子去阻挡左下角，右上角的横着两颗不可能用一颗子挡住，我们必胜；若它用两颗子全力阻挡右上角，我们也可以通过左下角来取得胜利。

3. 交互库下 $(x+2,y),\ (x+3,y-1)$，即

```
...x
o.xo
xxo.
.o..
```

此时我们下 $(x-1,y),\ (x+3,y-3)$,即

```
....x.
....x.
.o.xo.
xxxo..
..o...
```

此时若它用一颗子去阻挡左下角，右上角的竖着两颗不可能用一颗子挡住，我们必胜；若它用两颗子全力阻挡右上角，我们也可以通过左下角来取得胜利。

4. 交互库下 $(x+1,y-1),\ (x+3,y-1)$，即

```
...x
ooxo
xx..
.o..
```

此时交互库将要取得胜利！我们不会让这种事情发生，于是先挡一步，再紧攻一步，下 $(x,y-2),\ (x+3,y-3)$，即

```
...x.
x..x.
ooxo.
xx...
.o...
```

此时它若乱下不挡右上角，我们必然胜利；若它阻挡右上角（怎么样挡其实结果一样，下图只是例子）：

```
...xo
x.ox.
ooxo.
xx...
.o...
```

我们可以根据之前的下法，下 $(x,y-3),\ (x-1,y)$，此时棋盘状况如下：

```
.x..xo
.x.ox.
.ooxo.
xxx...
..o...
```

那么这一步又让交互库阵亡了，挡左上角时我们左下角四子成方，挡左下角时左上角亦可获得胜利。

5. 交互库下 $(x+1,y-1),\ (x+2,y-2)$，即

```
..ox
oox.
xx..
.o..
```

此时交互库将要取得胜利！我们不会让这种事情发生，于是先挡一步，再紧攻一步，下 $(x,y-2),\ (x+4,y-2)$，即

```
x.oxx
oox..
xx...
.o...
```

此时它若乱下不挡右上角，我们必然胜利；若它阻挡右上角（怎么样挡其实结果一样，下图只是例子）：

```
....o
x.oxx
ooxo.
xx...
.o...
```

我们可以根据之前的下法，下 $(x,y-3),\ (x-1,y)$，此时棋盘状况如下：

```
.x...o
.x.oxx
.ooxo.
xxx...
..o...
```

那么这一步又让交互库阵亡了，挡左上角时我们左下角四子成方，挡左下角时左上角亦可获得胜利。

其他三种情况也据此分类讨论。

## Code
经过压行处理，谨慎阅读。

```cpp
#include<bits/stdc++.h>
#define f2(x) for(int x=1;x<=2;x++)
#define M 1145
#define x_x 114
#define y_y 114
using namespace std;
bool m[M][M];
int x,y;
void print(int x1,int y1,int x2,int y2){cout<<x1<<" "<<y1<<endl<<x2<<" "<<y2<<endl;}
void print(int x,int y){cout<<x<<" "<<y<<endl;}
bool check(int x,int y,bool v){return (m[x][y]==v)?1:0;}
bool check(int x1,int y1,int x2,int y2,bool v){return (m[x1][y1]==v&&m[x2][y2]==v)?1:0;}
int main()
{
	print(x_x,y_y,x_x,y_y+1);
	f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
	if(check(x_x-1,y_y,x_x-1,y_y+1,0))print(x_x-1,y_y,x_x-1,y_y+1);
	else if(check(x_x+1,y_y,x_x+1,y_y+1,0))print(x_x+1,y_y,x_x+1,y_y+1);
	else if(check(x_x+1,y_y,x_x-1,y_y,1))
	{
		print(x_x,y_y+2,x_x+1,y_y+2);
		f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
		if(check(x_x+1,y_y+1,0))print(x_x+1,y_y+1);
		else if(check(x_x,y_y+3,x_x+1,y_y+3,0))print(x_x,y_y+3,x_x+1,y_y+3);
		else print(x_x-1,y_y+1,x_x-1,y_y+2);
	}
	else if(check(x_x+1,y_y+1,x_x-1,y_y+1,1))
	{
		print(x_x,y_y-1,x_x+1,y_y-1);
		f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
		if(check(x_x+1,y_y,0))print(x_x+1,y_y);
		else if(check(x_x,y_y-2,x_x+1,y_y-2,0))print(x_x,y_y-2,x_x+1,y_y-2);
		else print(x_x-1,y_y,x_x-1,y_y-1);
	}
	else if(check(x_x+1,y_y,1))
	{
		print(x_x+1,y_y+2,x_x+2,y_y+3);
		f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
		if(check(x_x+1,y_y+1,x_x,y_y+2,0))print(x_x+1,y_y+1,x_x,y_y+2);
		else if(check(x_x+2,y_y+2,x_x+1,y_y+3,0))print(x_x+2,y_y+2,x_x+1,y_y+3);
		else if(check(x_x+1,y_y+1,1))
		{
			print(x_x+2,y_y);
			if(check(x_x+1,y_y+3,1))
			{
				print(x_x+3,y_y+3);
				f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
				if(check(x_x+2,y_y+4,x_x+3,y_y+4,0))print(x_x+2,y_y+4,x_x+3,y_y+4);
				else if(check(x_x+2,y_y+2,x_x+3,y_y+2,0))print(x_x+2,y_y+2,x_x+3,y_y+2);
				else
				{
					print(x_x,y_y-1,x_x+3,y_y);
					f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
					if(check(x_x-1,y_y-1,x_x-1,y_y,0))print(x_x-1,y_y-1,x_x-1,y_y);
					else if(check(x_x+2,y_y+1,x_x+3,y_y+1,0))print(x_x+2,y_y+1,x_x+3,y_y+1);
					else print(x_x+2,y_y-1,x_x+3,y_y-1);
				}
			}
			else
			{
				print(x_x+2,y_y+4);
				f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
				if(check(x_x+1,y_y+3,x_x+1,y_y+4,0))print(x_x+1,y_y+3,x_x+1,y_y+4);
				else if(check(x_x+3,y_y+3,x_x+3,y_y+4,0))print(x_x+3,y_y+3,x_x+3,y_y+4);
				else
				{
					print(x_x,y_y-1,x_x+3,y_y);
					f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
					if(check(x_x-1,y_y-1,x_x-1,y_y,0))print(x_x-1,y_y-1,x_x-1,y_y);
					else if(check(x_x+2,y_y+1,x_x+3,y_y+1,0))print(x_x+2,y_y+1,x_x+3,y_y+1);
					else print(x_x+2,y_y-1,x_x+3,y_y-1);
				}
			}
		}
		else if(check(x_x+1,y_y+3,1))
		{
			print(x_x+3,y_y+2,x_x+3,y_y+3);
			f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
			if(check(x_x+2,y_y+4,x_x+3,y_y+4,0))print(x_x+2,y_y+4,x_x+3,y_y+4);
			else if(check(x_x+4,y_y+2,x_x+4,y_y+3,0))print(x_x+4,y_y+2,x_x+4,y_y+3);
			else print(x_x+2,y_y+2);
		}
		else
		{
			print(x_x+2,y_y+4,x_x+3,y_y+4);
			f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
			if(check(x_x+1,y_y+3,y_y+1,y_y+4,0))print(x_x+1,y_y+3,y_y+1,y_y+4);
			else if(check(x_x+2,y_y+5,y_y+3,y_y+5,0))print(x_x+2,y_y+5,y_y+3,y_y+5);
			else print(x_x+3,y_y+3);
		}
	}
	else
	{
		print(x_x-1,y_y+2,x_x-2,y_y+3);
		f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
		if(check(x_x-1,y_y+1,x_x,y_y+2,0))print(x_x-1,y_y+1,x_x,y_y+2);
		else if(check(x_x-2,y_y+2,x_x-1,y_y+3,0))print(x_x-2,y_y+2,x_x-1,y_y+3);
		else if(check(x_x-1,y_y+1,1))
		{
			print(x_x-2,y_y);
			if(check(x_x-1,y_y+3,1))
			{
				print(x_x-3,y_y+3);
				f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
				if(check(x_x-3,y_y+4,x_x-2,y_y+4,0))print(x_x-3,y_y+4,x_x-2,y_y+4);
				else if(check(x_x-3,y_y+2,x_x-2,y_y+2,0))print(x_x-3,y_y+2,x_x-2,y_y+2);
				else
				{
					print(x_x-3,x_x,y_y,y_y-1);
					f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
					if(check(x_x+1,y_y-1,x_x+1,y_y,0))print(x_x+1,y_y-1,x_x+1,y_y);
					else if(check(x_x-3,y_y+1,x_x-2,y_y+1,0))print(x_x-3,y_y+1,x_x-2,y_y+1);
					else print(x_x-3,y_y-1,x_x-2,y_y);
				}
			}
			else
			{
				print(x_x-2,y_y+4);
				f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
				if(check(x_x-1,y_y+3,x_x-1,y_y+4,0))print(x_x-1,y_y+3,x_x-1,y_y+4);
				else if(check(x_x-3,y_y+3,x_x-3,y_y+4,0))print(x_x-3,y_y+3,x_x-3,y_y+4);
				else
				{
					print(x_x,y_y-1,x_x-3,y_y);
					f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
					if(check(x_x+1,y_y-1,x_x+1,y_y,0))print(x_x+1,y_y-1,x_x+1,y_y);
					else if(check(x_x-3,y_y+1,x_x-2,y_y+1,0))print(x_x-3,y_y+1,x_x-2,y_y+1);
					else print(x_x-3,y_y-1,x_x-2,y_y-1);
				}
			}
		}
		else if(check(x_x-1,y_y+3,1))
		{
			print(x_x-3,y_y+2,x_x-3,y_y+3);
			f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
			if(check(x_x-3,y_y+4,x_x-2,y_y+4,0))print(x_x-3,y_y+4,x_x-2,y_y+4);
			else if(check(x_x-4,y_y+2,x_x-4,y_y+3,0))print(x_x-4,y_y+2,x_x-4,y_y+3);
			else print(x_x-2,y_y+2);
		}
		else
		{
			print(x_x-3,y_y+4,x_x-2,y_y+4);
			f2(i)scanf("%d %d",&x,&y),m[x][y]=1;
			if(check(x_x-1,y_y+3,x_x-1,y_y+4,0))print(x_x-1,y_y+3,x_x-1,y_y+4);
			else if(check(x_x-3,y_y+5,x_x-2,y_y+5,0))print(x_x-3,y_y+5,x_x-2,y_y+5);
			else print(x_x-3,y_y+3);
		}
	}
	return 0;
} 
```
