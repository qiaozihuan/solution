# 前言
水题...
# 分析
凸包上，会连 $2n-3$ 条线段,凸包内会连 $3n-3-3m$ 个线段奇数先手赢，偶数后手赢。
# ~~完结撒花~~
这当然不是重点，为了那些不会凸包的 OIer 们，我要讲一下凸包。
## Andrew 算法求凸包
首先将所有点排序，横坐标为第一关键字，纵坐标为第二关键字升序排序。
```cpp
bool cmp(Dote a,Dote b)
{
	if (a.x == b.x) return a.y < b.y;
	else return a.x < b.x; 
}
```
可以想见，最大和最小一定在凸包上。

逆时针以最大到最小为**上凸壳**，最小到最大为**下凸壳**。对于可以**下凸壳**建立 $hl$ 为栈，先压入两个初始点既 $Dotes_1$，$Dotes_2$（$Dotes$ 以下简称 $Ds$）判段新点是不是**左拐**，如果是则加入，不是则将前一个点出栈再加入。而遍历完**下凸壳**则反向遍历**上凸壳**使凸包闭合。

```cpp
	int tp = 0;                       
	sort(Ds+1,Ds+n+1,cmp);  
	hl[++tp] = 1;
	for (int i = 2;i <= n;i++) 
	{
		while (tp >= 2&&(Ds[hl[tp]] - Ds[hl[tp - 1]]) * (Ds[i] - Ds[hl[tp]]) <= 0) used[hl[tp--]] = 0;
	  	used[i] = 1;
	  	hl[++tp] = i;
	}
	int tmp = tp;  
	for (int i = n - 1;i > 0;i--)
    {
		if (!used[i]) 
		{
			while (tp > tmp&&(Ds[hl[tp]] - Ds[hl[tp - 1]]) * (Ds[i] - Ds[hl[tp]]) <= 0) used[hl[tp--]] = 0;
		    used[i] = 1;
		    hl[++tp] = i;
		}
    }
	for (int i = 1; i <= tp; ++i) Ns[i] = Ds[hl[i]];
	n = tp;
```
