考虑用一根直线描述这个节奏。

我们需要找到一根直线，满足 y 坐标差距最小。

考虑建一个 $n$ 个点，第 $i$ 个点坐标为 $(i,T_i)$ 用旋转卡壳求出 y 坐标差距最小的平行线夹住凸包。

答案为差距除以二（在中间的直线差距最小）

时间复杂度 $O(TN\log N)$ 

```cpp
db ans=1e100;
int j=2;
if(n<=2)return 0;
FOR(n){
	int ni=nxt(i);
	while (Dis(a[i], a[ni], a[j]) <= Dis(a[i], a[ni], a[nxt(j)])&&nxt(j)!=i)j = nxt(j);//dis:距离 
	db cur = diss(a[i], a[ni], a[j]);//diss:y坐标差距
	ans = min(ans, cur);
}
return ans;
```
