## 题面解释：
有一个 $4\times4$ 的矩阵，根据 $10$ 条限制条件（行，列，对角线）以及 $4$ 个已知点求出一种可行解。

## 思路分析：
这题第一感觉就是一道爆搜+剪枝的题，爆搜显然，下面考虑剪枝。~~很多dalao用了随机化呢，那蒟蒻就不用了。~~

1. 可行性剪枝

对于限制条件，若已经不可能求出答案，这里包括 $4$ 个点全已知不满足总和以及未知点不可能为正整数，那么结束递归。

>瞪眼发现，根据这几条限制，还能求出 $4$ 种别的限制：
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/uib3eloa.png?x-oss-process=image/resize,m_lfit,h_340,w_450)
>
>红色块：第一行+第四行+第一列+第四列+主对角线+逆对角线，这时发现，红色块计算了 $3$ 次，其余 $1$ 次。
>
>蓝色块：第二行+第三行+第一列+第四列+主对角线+逆对角线，这时发现，蓝色块计算了 $0$ 次，其余 $2$ 次。
>
>绿色块与蓝色块同理，黄色块可以直接用总和减去其他三种。

2. 优化搜索顺序

根据限制条件，可以预先求出每个点的范围（其实粗略计算即可）。然后优先枚举范围小的，这种优化方式在数独与类数独题中泛用性非常强。

3. 根据已知求未知

对于限制条件，若其余三点已经求出，我们可以直接计算最后一个点，这样可以省去对最后一个点的枚举。需要注意的是，回溯时同时需要撤回根据此时状态计算的点。

## AC Code：

当前**最优解**，这里只放核心代码。
```cpp
struct rk{int x,y;}q[13];
struct node{
	int m;//总和
	rk d[4];//四个点的坐标
	node(){m=0;memset(d,0,sizeof(d));}
}a[15];
int ans[4][4],lmt[4][4],f[4][4];
inline bool cmp(rk x,rk y){//优化搜索顺序
	return lmt[x.x][x.y]<lmt[y.x][y.y];
}
inline bool bk(){//排除不可行解
	for(int k=1;k<=14;k++){
		int res1=0,res2=4;
		for(int i=0;i<=3;i++)
			if(ans[a[k].d[i].x][a[k].d[i].y]>0)
				res1+=ans[a[k].d[i].x][a[k].d[i].y],res2--;
		if(res1+res2>a[k].m||!res2&&res1!=a[k].m)return 1;
	}
	return 0;
}
inline void add(int x){//固定值直接计算
	for(int k=1;k<=14;k++){
		int res1=0,res2=4,kx,ky;
		for(int i=0;i<=3;i++)
			if(ans[a[k].d[i].x][a[k].d[i].y]>0)
				res1+=ans[a[k].d[i].x][a[k].d[i].y],res2--;
			else kx=a[k].d[i].x,ky=a[k].d[i].y;
		if(res2==1)ans[kx][ky]=a[k].m-res1,f[kx][ky]=x;
	}
}
inline void del(int x){//回溯
	for(int i=0;i<=3;i++)
		for(int j=0;j<=3;j++)
			if(f[i][j]==x)
				ans[i][j]=f[i][j]=0;
}
void dfs(int o){
	int x=q[o].x,y=q[o].y;
	if(o>12){print();exit(0);}
	if(bk())return;
	if(ans[x][y]){dfs(o+1);return;}
	for(int i=1;i<=lmt[x][y];i++){
		ans[x][y]=i;if(bk())continue;
		add(o),dfs(o+1),del(o);
	}
	ans[x][y]=0;
}
```
