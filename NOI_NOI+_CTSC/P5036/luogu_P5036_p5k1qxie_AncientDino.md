## 1. 思路部分

### 1.1 筛边

首先属于基操的是我们要筛边。

（此处默认你已经筛完了）

先约定有两数 $x,y$ 需要我们判断边权，$col_w$ 表示 $w$ 的颜色，$wei_{i,j}$ 为我们给 $(i,j)$ 的边权

显然如果两点颜色相同（即满足 $col_x=col_y$），连通块是要减少 $1$ 个的，即:

$$wei_{x,y}=-1 $$

那么如果两点颜色不相同（即 $col_x \ne col_y$），连了没用，那就没有贡献，即是 $0$ 了，即：

$$wei_{x,y}=0$$

### 1.2 排序

用一个 $\text{sort}$ 显然是每个人都能想得到的。

但是关键在于如何设置排序规则，即 $\text{cmp}$ 函数。

因为我们设置了边权啊，而且我们想要保留尽可能多的连通块，所以我们把边权从大到小排序呗。这样 $0$ 的边就会被先考虑呗，连通块就多了啊。

于是我们就按照题目里说的一大堆排序规则排一下就好啦。
 
```cpp
bool cmp(Edge x,Edge y)  
{
	if(x.w==y.w)       //当边权相同时
	{
		if(x.u+x.v==y.u+y.v)   //如果按照题目说的起点终点和也相同
			return min(x.u,x.v)<min(y.u,y.v); //那就比较最小值
		return x.u+x.v<y.u+y.v;  //于是比较起点终点和
	}
	return x.w>y.w;      //那就我们要保存尽量多的连通块，边权大的（即是 0 的优先）
}
```

### 1.3 kruskal

排序后初始化并查集，遍历每一条边。

当这条边的初始点和目标点不在同一并查集内时合并，并且输出。

## 2. Code & 闲话

### 2.1 Code

（仅核心）

```cpp
bool cmp(Edge x,Edge y)
{
	if(x.w==y.w)
	{
		if(x.u+x.v==y.u+y.v)
			return min(x.u,x.v)<min(y.u,y.v);
		return x.u+x.v<y.u+y.v;
	}
	return x.w>y.w;
}

	sort(p+1,p+1+tot,cmp);
	init(n+1);
	for(int i=1;i<=tot;i++)
	{
		if(find(p[i].u)!=find(p[i].v))
		{
			unity(p[i].u,p[i].v);
			printf("%d %d\n",p[i].u,p[i].v);
		}
	}

```

### 2.2 闲话

实际上根本没有紫题的难度，非常直观。

完结撒花(p≧w≦q)！！！！！！
