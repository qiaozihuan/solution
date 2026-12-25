解法：搜索 + 随机化（思维较简单）

## 题意简述

构造一个 $4 \times 4$ 的正整数矩阵。

使矩阵的每行、每列以及两条对角线之和符合给定的数。

矩阵中有 $4$ 个已经被确定的数。

保证给定的数据有解。

# 解法

首先，看到这么小的数据范围，第一想法肯定是搜索。

对于普通的搜索方式我就不做过多介绍了，相信其他题解已经讲得很详细了。

## 搜索的优化

此题比较像幻方或数独，这使得我在剪枝的时候有了一个奇妙的想法。

人类是如何填幻方或数独的，**能不能让我们的算法模拟人类的填法？**

对于玩过数独的人来说，众所周知，填数独的基本技巧：

>
> 当一行、一列或一条对角线中只剩一个没有填的方格时，可以立即根据该行、该列、该对角线的总和算出此方格应填的值。
>

### 如何用计算机来实现呢？

预处理出每行、每列、两条对角线还没填的数的总和，以及还没填的数的个数，并在搜索时相应维护这些值。

当发现当前位置是该行、该列或对角线中唯一没有确定的数时，立即根据没填的数的总和确定这个位置的值。

*注：当该位置是很多行、列、对角线中唯一未确定的值时，记得判断这几个值有无冲突。*

### 意外的剪枝

因为矩阵中都是正整数，所以对当前位置所处行、列、对角线的剩余数之和去最小值作为取值上限。

但是你会发现还是过不去，怎么办？

当你迷茫的时候，当你疯狂的时候，当你无聊的时候，当你不想写的时候，请想起我们的终极救星——

## 随机化

在当前位置的取值范围内随机搜索 $5$ 次。

如果整个搜索完后发现无解，那就再搜一遍，直到有解为止！

然后就过了。

## 完整代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int last_hang[4],last_lie[4],last_dj,last_fdj,un_hang[4],un_lie[4],un_dj,un_fdj;

struct node
{
	bool fixed;
	int value;
}maps[4][4];

void print()
{
	int i,j;
	for(i = 0;i < 4;i++)
	{
		for(j = 0;j < 4;j++)
		    printf("%d ",maps[i][j].value);
        printf("\n");
	}
}

void add(int x,int y,int reverse)
{
	const int add_value = maps[x][y].value * reverse;
	last_hang[x] -= add_value;
	last_lie[y] -= add_value;
	un_hang[x] -= reverse;
	un_lie[y] -= reverse;
	if(x == y)
	{
		last_dj -= add_value;
		un_dj -= reverse;
	}
    if(x + y == 3)
	{
	    last_fdj -= add_value;
	    un_fdj -= reverse;
	}
}

int get_min(int x,int y)
{
	int result = min(last_hang[x],last_lie[y]);
	if(x == y) result = min(result,last_dj);
    if(x + y == 3) result = min(result,last_fdj);
    return result;
}

vector <int> get_value(int x,int y)
{
	vector <int> result;
	if(un_hang[x] == 1)           result.push_back(last_hang[x]);
    if(un_lie[y] == 1)            result.push_back(last_lie[y]);
    if(x == y && un_dj == 1)      result.push_back(last_dj);
    if(x + y == 3 && un_fdj == 1) result.push_back(last_fdj);
    return result;
}

void dfs(int x,int y)
{
    if(x == 4)
	{
		print();
		exit(0);
	 } 
    if(y == 4)
    {
    	dfs(x + 1,0);
    	return;
	}
    if(maps[x][y].fixed)
    {
    	dfs(x,y + 1);
    	return;
	}
	vector <int> ready_value = get_value(x,y);
	if(ready_value.size())
	{
		const int now_value = *ready_value.begin();
		int i;
		for(i = 1;i < ready_value.size();i++)
		    if(ready_value[i] != now_value)
		        return;
        if(now_value > get_min(x,y) || now_value <= 0)
            return;
        maps[x][y].value = now_value;
        add(x,y,1);
        dfs(x,y + 1);
        add(x,y,-1);
        maps[x][y].value = 0;
        return;
	}
	const int lowest = 1,highest = get_min(x,y);
	if(highest < lowest)
	    return;
	int try_times = 5;
	while(try_times--)
	{
		maps[x][y].value = lowest + rand() % (highest - lowest + 1);
		add(x,y,1);
		dfs(x,y + 1);
		add(x,y,-1);
		maps[x][y].value = 0;
	}
}

int main()
{
	srand(time(NULL));
	int i,x,y;
	for(i = 0;i < 4;i++)
	{
	    scanf("%d",last_hang + i);
	    un_hang[i] = 4;
	}
    for(i = 0;i < 4;i++)
    {
        scanf("%d",last_lie + i);
        un_lie[i] = 4;
    }
    scanf("%d %d",&last_dj,&last_fdj);
    un_dj = un_fdj = 4;
    for(i = 0;i < 4;i++)
    {
    	scanf("%d %d",&x,&y);
    	scanf("%d",&maps[x][y].value);
    	maps[x][y].fixed = true;
    	add(x,y,1);
    }
    while(true)
        dfs(0,0);
	return 0;
}
```
