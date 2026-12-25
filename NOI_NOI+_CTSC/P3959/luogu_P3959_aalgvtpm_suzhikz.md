状压模版题。

先思考下什么东西会对答案有影响，一个是深度，一个是题目给的权值。

那我们可以直接枚举层。

那状压的东西就很明了了，一个是深度，一个是走过的点。我们预处理下能到的点，直接做即可。

转移方程式为 $dp_{i,j}=\min_{v\in to_i}dp_{v\oplus i,j-1}+k\times w(v\oplus i,i)$。第一维是遍历过的点，第二维是层数。枚举子集的子集的时间复杂度是 $O(3^n)$ 的，具体原因[推荐一篇博客](https://www.cnblogs.com/CDOI-24374/p/15876755.html)，总的时间复杂度是 $O(3^n\times n^2)$。

```cpp
for(int i=1;i<(1<<n);i++){
	for(int j=0;j<n;j++){
		for(int k=0;k<n;k++){
			if(((1<<k)&i)&&g[j][k]!=g[13][13]){
				to[i]|=(1<<j);
			}
		}
	}
}
```

这一部分是预处理能到的点。


```cpp
for(int i=2;i<(1<<n);i++){//枚举深度
	for(int j=i-1;j;j=(j-1)&i){//枚举子集的常见方式
		if((to[j]|i)==to[j]){//能到
			int summ=0;
			int book=i^j;
			for(int k=0;k<n;k++){
				if((1<<k)&book){//如果是新增的点
					int tmp=998244353;
					for(int l=0;l<n;l++){//枚举最小的边
						if((1<<l)&j){
							tmp=min(tmp,g[l][k]);
						}
					}
					summ+=tmp;
				}
			}
			for(int k=1;k<n;k++)
			dp[k][i]=min(dp[k][i],dp[k-1][j]+summ*k);//记得乘上深度
		}
	}
}
```

这是 dp 的主体部分。
